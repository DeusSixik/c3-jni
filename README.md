# c3-jni

> C3 port of the Java Native Interface (JNI). A complete, type-safe, and low-level bridge for JVM interoperability.

**c3-jni** provides full bindings for the Java Native Interface (JNI) to the [C3 programming language](https://c3-lang.org/). It is designed for developers who need maximum performance, zero-overhead memory sharing (like Direct ByteBuffers), and a safer alternative to traditional C/C++ JNI.

## Design Philosophy

c3-jni is a zero-cost abstraction over the standard JNI. It provides:
* Struct-based vtable dispatch instead of macro-based C APIs.
* Strong typing for object handles (e.g., `Jclass`, `Jstring`, and `JmethodID` are distinct types, not just `void*`).
* Safer variadic call helpers utilizing C3 macros.
* No hidden allocations or opaque runtime: you are in full control of the memory and execution flow.

## Comparison

| Feature | C JNI | c3-jni |
| :--- | :--- | :--- |
| Type safety | No | Yes |
| Variadic safety | No (unsafe `va_list`) | Yes (C3 `$vacount` macros) |
| Vtable ergonomics | Awkward double pointers | Clean struct calls |
| Zero overhead | Yes | Yes |
| Direct buffers | Yes | Yes |

## Installation

This library is a drop-in module. Simply download the `jni.c3` file and place it in your C3 project's source directory (e.g., `src/jni/jni.c3`).

**Tested with:**
* OpenJDK 21
* GraalVM CE 21 (OpenJDK 64-Bit Server VM)

## Quick Start

### 1. The Java Side
```java
package dev.sixik;

public class NativeBridge {
    static {
        System.loadLibrary("c3_jni");
    }

    // Declare a native method
    public native void sayHello();

    public static void main(String[] args) {
        new NativeBridge().sayHello();
    }
}
```

### 2. The C3 Side
```c3
module main;
import jni;
import std::io;

// Export the function with the exact JNI naming convention
fn void sayHello(jni::JNIEnv env_ptr, jni::Jobject obj) 
    @export("Java_dev_sixik_NativeBridge_sayHello")
{
    // 1. Initialize the Smart Wrapper
    jni::Jni jni = { env_ptr, *env_ptr };

    // 2. Use JNI methods safely and cleanly
    jni::Jclass sysClass = jni.findClass("java/lang/System");
    if (sysClass == null) return;
    
    io::printn("Hello from C3 via JNI!");
}
```

## Threading Model

JNI has strict rules regarding OS threads.
* **JNIEnv is thread-local:** You cannot share a `jni::JNIEnv` pointer across different native threads.
* **Manual Attachment:** If you spawn a native thread in C3, you must explicitly attach it to the JVM using `JavaVM.attachCurrentThread` before making any JNI calls.
* **Concurrency:** The smart wrapper (`jni::JNI`) is NOT Send/Sync across threads.

## References & GC Semantics

Memory management across the language boundary requires manual supervision.
* **Local References:** Behave exactly like standard JNI. They are automatically freed when the native method returns control to Java.
* **Global References:** Must be explicitly created (`newGlobalRef`) and manually deleted (`deleteGlobalRef`). Failing to delete them will cause memory leaks in the JVM.
* **DirectByteBuffers:** The JVM does not manage the native memory backing a DirectByteBuffer. You are entirely responsible for calling `mem::free` in C3 when the buffer is no longer needed by the Java application.

## Error Handling

JNI is notoriously silent when errors occur.
* Functions returning object handles will return `null` on failure.
* Exception checking is strictly manual. Use `jni.exceptionCheck()` after invoking Java methods that might throw exceptions.
* No panic or abort is performed by the library; you must handle JVM errors explicitly.

## Advanced: High-Performance Initialization (JNI_OnLoad)

For high-performance applications, it is highly recommended to cache `MethodID` and `FieldID` during library load to avoid expensive string lookup overhead during runtime.

```c3
module main;
import jni;

// Global VM pointer
jni::JavaVM g_vm = null;

fn int JNI_OnLoad(jni::JavaVM vm, void* reserved) @export("JNI_OnLoad") 
{
    g_vm = vm;
    
    jni::JNIEnv env_ptr;
    jni::JNIInvokeInterface* invoke_vtable = *vm;
    
    // Request JNI 21 environment
    if (invoke_vtable.getEnvFn(vm, (void**)&env_ptr, jni::JNI_VERSION_21) != jni::JniResult.JNI_OK) {
        return -1; // Fail load if version is unsupported
    }

    jni::Jni jni = { env_ptr, *env_ptr };

    // TODO: Cache your MethodIDs, FieldIDs, or call jni.registerNatives() here
    
    return jni::JNI_VERSION_21;
}

fn void JNI_OnUnload(jni::JavaVM vm, void* reserved) @export("JNI_OnUnload") 
{
    // Clean up Global References here
    g_vm = null;
}
```
