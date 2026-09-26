# c3-jni

> Java Native Interface (JNI) bindings for the [C3 language](https://c3-lang.org/) — the complete JNIEnv function table in a single file, with a thin wrapper that lets you call JNI like normal methods.

**c3-jni** is a single C3 source file (`src/jni.c3`, module `jni`). It declares the full JNI function table (`JNINativeInterface`) and wraps it in a small `Jni` struct, so you write `jni.findClass("...")` or `jni.callIntMethod(...)` instead of dereferencing double function pointers by hand.

* **Complete vtable** — every JNI table function, up to and including `getModule` and `isVirtualThread`.
* **JavaVM interface wrapped** — a `Jvm` struct over the invocation table (`getEnv`, `attachCurrentThread`, `detachCurrentThread`, `attachCurrentThreadAsDaemon`, `destroyJavaVM`), plus `JNI_VERSION_*` constants.
* **Zero overhead** — plain type aliases and direct vtable calls. No allocations, no hidden runtime, no threads spawned behind your back.
* **Three calling styles** for invoking Java methods: a variadic macro (args packed into `JValue[]` automatically), `*V` (va_list) and `*A` (`JValue*`) variants.
* **Self-contained** — no `jni.h`, no include paths, nothing to generate. The module only relies on the JNI function table the JVM hands you at runtime.

## Requirements

* The [c3c](https://c3-lang.org/) compiler.
* Any JVM with the standard JNI function table. The table layout has been binary-stable since JNI 1.2 — new functions are only appended — but the trailing `getModule` (JDK 9+) and `isVirtualThread` (JDK 19+) entries exist only on newer JVMs, so do not call them blindly on old ones.
* Build native code with the same bitness as the JVM (64-bit JVM → 64-bit library).

## Installation

Copy `src/jni.c3` anywhere in your project so the `jni` module gets compiled — in the default c3c layout, `lib/jni/jni.c3` — and add `import jni;`.

## Quick start

### 1. The Java side

```java
package dev.sixik;

public class NativeBridge {
    static {
        System.loadLibrary("c3_jni");
    }

    public native void sayHello();

    public static void main(String[] args) {
        new NativeBridge().sayHello();
    }
}
```

The exported symbol must be named `Java_<package>_<class>_<method>`; underscores and overloads have their own encoding rules — see the [JNI spec, "Resolving Native Method Names"](https://docs.oracle.com/en/java/javase/21/docs/specs/jni/design.html#resolving-native-method-names). Note that C3 requires lowercase function names — the JNI symbol is set purely by `@export` (e.g. `fn jint jniOnLoad(...) @export("JNI_OnLoad")`).

### 2. The C3 side

```c3
module main;
import jni;
import std::io;

fn void sayHello(jni::JNIEnv env, jni::Jobject obj)
    @export("Java_dev_sixik_NativeBridge_sayHello")
{
    // Wrap the raw JNIEnv once per native call.
    // JNIEnv is "pointer to function table", so:
    //   env  -> JNINativeInterface**   (what Java passed)
    //   *env -> JNINativeInterface*    (the table itself)
    jni::Jni jni = { env, *env };

    jni::Jclass sysClass = jni.findClass("java/lang/System");
    if (sysClass == null) return; // findClass failed -> a Throwable is pending in the JVM

    io::printn("Hello from C3 via JNI!");
}
```

### 3. Build & run

Compile your C3 code as a **dynamic library** (e.g. `c3c dynamic-lib`, or a dynamic-library target in your `project.json`). Name the artifact `c3_jni` (`c3_jni.dll` on Windows, `libc3_jni.so` on Linux, `libc3_jni.dylib` on macOS) and place it where the JVM can find it:

```bash
java -Djava.library.path=. dev.sixik.NativeBridge
```

## The `Jni` wrapper

All functionality hangs off one struct:

```c3
struct Jni {
    JNIEnv env;                 // the env pointer Java gave you
    JNINativeInterface* vtable; // the function table (*env), cached once
}
```

Initialize it at the top of every exported native function (or after attaching a thread) and then call JNI through it — the wrapper passes `self.env` into the table for you.

## Calling Java methods

Every `call<Ret>Method` family (`Object`, `Boolean`, `Byte`, `Char`, `Short`, `Int`, `Long`, `Float`, `Double`, `Void`) comes in three styles, for instance, static and non-virtual calls:

| Style | Arguments | Notes |
| :--- | :--- | :--- |
| plain (macro) | variadic | Args are packed into a `JValue[]` at compile time via `$vacount`/`$vaarg`. Zero args is fine. |
| `*V` | `VaList` (C `va_list`) | Provided for completeness; constructing a `va_list` is platform-specific, so prefer the other two. |
| `*A` | `JValue*` array | Full manual control over argument packing. |

```c3
// `list` is a Jobject pointing at a java.util.ArrayList instance
jni::Jclass    cls    = jni.getObjectClass(list);
jni::JmethodID sizeId = jni.getMethodID(cls, "size", "()I");
jint size = jni.callIntMethod(list, sizeId); // no args -> empty JValue[]
```

## Strings

```c3
// `jstr` is a Jstring received from Java
char* utf = jni.getStringUTFChars(jstr, null);
defer jni.releaseStringUTFChars(jstr, utf); // released on scope exit
// ... use `utf` as a NUL-terminated modified-UTF-8 C string ...
```

Both the Unicode and the modified-UTF-8 families are wrapped: `newStringUTF` / `getStringUTFChars` / `getStringUTFLength` / `getStringUTFRegion`, as well as `getStringChars` / `getStringLength` / `getStringRegion` and the `*Critical` variants. `newString(unicode, len)` builds a `Jstring` from a UTF-16 buffer; `newStringUTF(bytes)` from modified UTF-8.

## Arrays and direct buffers

* Typed arrays (`JbyteArray`, `JintArray`, ...): `new*Array`, `get*ArrayElements` / `release*ArrayElements`, `get*ArrayRegion` / `set*ArrayRegion`, plus `getPrimitiveArrayCritical` / `releasePrimitiveArrayCritical` for zero-copy access.
* Object arrays: `newObjectArray`, `get/setObjectArrayElement`.
* Direct ByteBuffers: `newDirectByteBuffer`, `getDirectBufferAddress`, `getDirectBufferCapacity` — the standard zero-overhead way to share native memory with Java.

## API map

| Group | Wrapped functions |
| :--- | :--- |
| Classes & members | `findClass`, `defineClass`, `getObjectClass`, `getSuperclass`, `isAssignableFrom`, `isInstanceOf`, `getMethodID`, `getStaticMethodID`, `getFieldID`, `getStaticFieldID`, `fromReflectedMethod`/`Field`, `toReflectedMethod`/`Field` |
| Objects | `allocObject`, `newObject` (macro), `newObjectV/A` |
| Method calls | `call<Ret>Method` + `*V`/`*A`, `callStatic<Ret>Method`, `callNonvirtual<Ret>Method` |
| Fields | `get<Ret>Field`/`set<Ret>Field`, `getStatic<Ret>Field`/`setStatic<Ret>Field` |
| References | `newGlobalRef`, `deleteGlobalRef`, `newLocalRef`, `deleteLocalRef`, `newWeakGlobalRef`, `deleteWeakGlobalRef`, `pushLocalFrame`, `popLocalFrame`, `ensureLocalCapacity`, `getObjectRefType` |
| Strings | UTF and Unicode families, including `*Critical` |
| Arrays | new / elements / region / critical for all primitive types, object arrays |
| Native registration | `registerNatives`, `unregisterNatives` (`JNINativeMethod`) |
| Monitors | `monitorEnter`, `monitorExit` |
| Exceptions | `throw`, `throwNew`, `exceptionOccurred`, `exceptionDescribe`, `exceptionClear`, `exceptionCheck`, `fatalError` |
| VM (env side) | `getVersion`, `getJavaVM` |
| JavaVM side (`Jvm`) | `destroyJavaVM`, `attachCurrentThread`, `detachCurrentThread`, `getEnv`, `attachCurrentThreadAsDaemon`, plus `jniOf` / `attachCurrentThreadJni` helpers returning a ready `Jni` |
| Direct buffers | `newDirectByteBuffer`, `getDirectBufferAddress`, `getDirectBufferCapacity` |
| Misc | `getModule`, `isVirtualThread` |

## Types

`jni.c3` defines the usual JNI aliases; reference types are all `void*`, `JmethodID`/`JfieldID` are opaque typed pointers:

| C3 alias | Underlying type | Java counterpart |
| :--- | :--- | :--- |
| `Jboolean` | `bool` | `boolean` |
| `Jbyte` | `char` (8-bit) | `byte` |
| `Jchar` | `ushort` | `char` |
| `Jshort` | `short` | `short` |
| `Jint`, `Jsize` | `int` | `int` |
| `Jlong` | `long` | `long` |
| `Jfloat` | `float` | `float` |
| `Jdouble` | `double` | `double` |
| `Jobject`, `Jclass`, `Jstring`, `Jarray`, `Jthrowable`, `Jweak`, `J<Type>Array` | `void*` | references |
| `JmethodID`, `JfieldID` | opaque pointer | IDs returned by `get*MethodID`/`get*FieldID` |

Arguments to the variadic macros and the `*A` variants are packed into a `JValue` union:

```c3
union JValue {
    bool z; char b; ushort c; short s;
    int i; long j; float f; double d; Jobject l;
}
```

## Constants

```c3
jni::JniVersion.JNI_VERSION_1_1 / JNI_VERSION_1_2 / JNI_VERSION_1_4 / JNI_VERSION_1_6 / JNI_VERSION_1_8
jni::JniVersion.JNI_VERSION_9 / JNI_VERSION_10 / JNI_VERSION_19 / JNI_VERSION_20 / JNI_VERSION_21
jni::JniResult.JNI_OK / JNI_ERR / JNI_EDETACHED / JNI_EVERSION / JNI_ENOMEM / JNI_EEXIST / JNI_EINVAL
jni::JNI_TRUE / jni::JNI_FALSE                  // jboolean
jni::JNI_COMMIT / jni::JNI_ABORT                // Release*ArrayElements modes
jni::JobjectType.JNI_INVALID_REF_TYPE / JNI_LOCAL_REF_TYPE / JNI_GLOBAL_REF_TYPE / JNI_WEAK_GLOBAL_REF_TYPE
```

`JniVersion`, `JniResult` and `JobjectType` are distinct `constdef`/`enum` types — a good thing, but it means an explicit `(jint)` cast is needed when a constant flows into a plain `int` (e.g. `return (jint)jni::JniVersion.JNI_VERSION_1_8;`).

## Memory rules that do not go away

* **Local references** are freed when the native method returns to Java. In long loops, call `deleteLocalRef` explicitly or bracket the loop with `pushLocalFrame`/`popLocalFrame`.
* **Global references** (`newGlobalRef`) live until you call `deleteGlobalRef`. Forgetting to delete leaks the JVM.
* **Weak global references** (`newWeakGlobalRef`) must be released with `deleteWeakGlobalRef` and may be collected at any time.
* **Direct ByteBuffers**: the JVM does not manage the memory you hand to `newDirectByteBuffer`. Freeing it is entirely your job.
* **Critical sections** (`getStringCritical`, `getPrimitiveArrayCritical`): no other JNI calls between get and release, and keep them short.

## Error handling

JNI is silent when things go wrong — the module does not change that, by design:

* Functions returning objects/IDs return `null` on failure.
* Exceptions are **not** thrown across the boundary. Check `jni.exceptionCheck()` after calls that can throw; a pending exception must be handled (`exceptionOccurred` + `exceptionClear`, or return to Java immediately) before most other JNI calls.
* Nothing in the library panics or aborts. If you want to fail loudly, `jni.fatalError("msg")` does exactly what the JNI spec says it does.

## Threading

* A `JNIEnv` — and therefore a `Jni` wrapper — is **thread-local**. Never cache it in a global or pass it to another thread.
* Native threads you spawn yourself must be attached to the JVM before any JNI call. Wrap the VM handle once and use the invocation interface:

```c3
jni::Jvm jvm = { g_vm, *g_vm }; // g_vm kept from JNI_OnLoad

jni::Jni jni = jvm.attachCurrentThreadJni(null);
if (jni.env == null) return; // attach failed
defer jvm.detachCurrentThread();
```

* `JNI_OnLoad` receives the `JavaVM` — keep it if you plan to attach threads later, and use it to verify the JNI version:

```c3
jni::JavaVM g_vm;

fn jint jniOnLoad(jni::JavaVM vm, void* reserved) @export("JNI_OnLoad")
{
    g_vm = vm;

    // Request JNI 1.8 and get a ready-to-use Jni for the loading thread
    jni::Jvm jvm = { vm, *vm };
    jni::Jni jni = jvm.jniOf(jni::JniVersion.JNI_VERSION_1_8);
    if (jni.env == null) return (jint)jni::JniResult.JNI_ERR;

    // TODO: cache MethodIDs / FieldIDs or call jni.registerNatives(...) here

    return (jint)jni::JniVersion.JNI_VERSION_1_8;
}
```

## Status & known gaps

* Vtable and JavaVM coverage is complete; the library is a thin, honest binding — it deliberately adds no safety net beyond the wrapper structs.
* The variadic macros pack arguments at compile time (`packValue` reinterprets each argument's bits into the matching `JValue` member); if a macro ever misbehaves, the equivalent `*A` variant is always available.
* Tested against OpenJDK 21 (Windows x64): core paths — method calls, strings, arrays, `JNI_OnLoad`/`GetEnv` — run against a live JVM.

## References

* [JNI specification and design overview](https://docs.oracle.com/en/java/javase/21/docs/specs/jni/design.html)
* [C3 language documentation](https://c3-lang.org/docs/)
