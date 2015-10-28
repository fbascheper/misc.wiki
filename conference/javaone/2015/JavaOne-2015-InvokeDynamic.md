#  Invoke dynamic (JSR-292) for mere mortals (i.e. not compiler writers)

## Dynamic Typing
### What is dynamic typing?
* Dynamic typing is **NOT** type inference.
  Example: `val x = 1 + 2 + 3` x is int
* Dynamic typing is **NOT** weak typing.
  Example: `a ="40"`  a is any type (?)

### Dynamically typed languages:
* Allow more programs, but have to do more runtime cheks
* No perfect type information at compile time

## JVM Support of invocation
### Original Invocation lineup
* Invokestatic (class method)
* Invoke virtual: instance method
* Invoke interface: interface method 
* Invoke special: everything else (private, super class, constructors)

### Poor dynamic languages on JVM?
* Invocation logic is NOT baked into the JVM, like it is for Java
* We need to fall back on reflection.
  * Slow, because
     * Inlining is the bulk of all optimizations
     * Reflection inhibits inlining.
     * All arguments are Objects (boxing!)


### Solution: Invocate dynamic (Indy)
* Definition of the `java.lang.Invoke` API
  * Method handle
    * Characteristics:
       * Points to a method
       * Is a "function pointer"
       * Polmorphic signature
    * Early performance was not optimal, but improved tremendously with lambda forms
    * Now often *significantly* faster than reflection
  * CallSite
    * Basically a reification of the Method Handle itself
    * This method handle can be modified at runtime (e.g. another method will be called)
  * Bootstrap method (BSM)
    * The first time invoke dynamic method is called, the bootstrap method is called, which:
      * Determines which dynamic method is to be called first.
      * Creates the initial CallSite for this method
      * Calls the method

### Indy lifecycle
1. A specific indy invocation is executed for the first time
2. Bootstrap method is called and finds (or generates?!) a method to run
3. Bootstrap method creates the callsite for this indy operation
4. Bootstrap method calls the method pointed to by the callsite
5. All subsequent calls jump to the method pointed to (at that time) by the CallSite

### Important: linkage is **not** the same as Invocation
* Linkage (i.e. bootstrap)
  - is expensive
  - is usually done only once
* Invocation
  - is done a lot
  - only needs a jmp / call (and possibly a guard)

### Take-aways
* InvokeDynamic lets us programmatically alter linkage
* Then gets out of the way (linkage is not invocation)
* The invoke api can often be used without indy (e.g. reflection!)
* JVM is a great platform for any language

### Additional info
* [JVM language summit](http://openjdk.java.net/projects/mlvm/jvmlangsummit)
* [Linkers and Loaders by John R. Levin](http linker.iecc.com)
* [John Rose blog](https://blogs.oracle.com/jrose)
