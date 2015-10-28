# Project Jigsaw : under the hood

Modularity landscape

part 1 - Accessibility and readability
part 2 - Different kinds of modules
part 3 - Loaders and layers



part 1 - Accessibility and readability

1995-2015
* public
* protected
* <package>
* private

New accessibility levels after 2015
* public to everyone
* public but only to specific modules
* public only within a module

==> public no longer means accessible to anyone


## Examples:

### `rc/java.sql/module-info.java`
module java.sql {
  exports java.sql;
  exports javax.sql;
  exports javax.transaction.xa;
}


# You could try to implement encapsulation using classloader delegation
  --> could be circumvented by passing around class objects
  --> also no reliable way of module versioning

# Answer 

Readability:
module x reads module y
module X {
  requires Y;
}

module y exports to x
module Y {
  exports Z;
]


But what if 
* transaction requires Logger
* a user of transaction would also need to import java.logging

Fixed by *implied* readability
--> module java.sql {
  requires public java.logging;
  requires public java.sql.time;
}


THis allows implementors to refactor their code (use another logging framework)
without clients noticing. 



More thins:

Core Reflection:

void doSomting(Class<?> c) {
  Method[] ms = c.getDeclareMethods();
  ms[0].invoke(....);
}

==> These will perform the same checks, otherwise this would be true, including setAccessible(true)

If the calling module cannot read a class because it

SUmmary:
* used to be simple check
* now enforces ..

(see photo)

=======================
#

## Named modules and unnamed modules

* Anything exported by named modules can be read by the unnamedmodule
* Whats exports the unnamed module?
  --> Named modules CANNOT read unnamed module

The answer: automatic modules
* Move the file to the module path.
* Named from the jar file name

* An automatic module reads
** everything from the jdk
** the unnamed modules
** the unnamed module

* Automatic odule reads the unnamed module
* The unnamed module exports all packages.

Automatic modules are the 'necessary evil'
