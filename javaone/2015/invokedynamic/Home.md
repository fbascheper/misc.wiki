#  Invoke dynamic (JSR-292) for mere mortals (i.e. not compiler writers)

## Motivation 
* Understand javap output better
* Understand value JVM has als multi-language JVM.
** Groovy
** Ceylon
** Fortress
** Kotlin
** Scala

## Non Java language wish list
* Continuation
* Dynamic invocation
* Tail recursion
* Interface injection
* Other stuff

## Dynamic typing

Dynamic typing != type inference 
`val x = 1 + 2 + 3` x is int

Dynamic typing != weak typing
`a ="40"`  a is any type (?)

### Dynamically typed languages:
* Allow more programs, but have to do more runtime cheks
* No perfect type information at compile time

### Original Invocation lineup
* Invokestatic (class method)
* Invoke virtual: instance method
* Invoke interface: interface method 
* Invoke special: everything else (private, super class, constructors)

### Poor dynamic languages on JVM?
* Invocation logic is NOT baked into the JVM, like it is for Java
* We need to fall back on reflection.
  ** Slow, because
     *** Inlining is the bulk of all optimizations
     *** Reflection inhibits inlining.
     *** All arguments are Objects (boxing!)

### Invocate dynamic (Indy)
* No clear way to express in Java language
* Important milestone for JVM
  ** First new instruction in decades
  ** First new JVM feature to mainly target non-java languages


### `java.lang.Invoke` API
* Method handle
** Characteristics:
   *** Points to a method
   *** Is a "function pointer"
   *** Polmorphic signature
** Early performance was not optimal, but improved tremendously with lambda forms
** Now often *significantly* faster than reflection   

* CallSite
** Basically a reification of the Method Handle itself
** This method handle can be modified at runtime (e.g. another method will be called)

* Bootstrap method (BSM)
** The first time invokedynamic method is called, the
** Creates the initial callsite, after determining which method is to be called.

### Indy lifecycle
1. A specific indy invocation is executed for the first time
2. Bootstrap method is called and if finds (generates?!) a method to run
3. Bootstrap method creates the callsite for this indy operation
4. Bootstrap method calls the method pointed to by the callsite
5. All subsequent calls jump to the method pointed to (at that time) by the CallSite

### Linkage != Invocation
* Linkage (i.e. bootstrap)
  - usually only once
  - is expensiv
* Invocation 
  - done a lot
  - only needs a jmp/ call (and possibly a guard)

### Takeaways
* Invokedynamic lets us programmatically alter linkage
* Then gets out of the way (linkage != invocation) 
* The invoke api can often be used without indy (reflection!)
* JVM is a great platform for any language

### Additional info
* [JVM language summit](http://openjdk.java.net/projects/mlvm/jvmlangsummit)
* [Linkers and Loaders by John R. Levin](http linker.iecc.com)
* [John Rose blog](https://blogs.oracle.com/jrose)
