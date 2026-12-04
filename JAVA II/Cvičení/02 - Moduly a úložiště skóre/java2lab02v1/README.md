# Java 2 - Exercise 2 v1 - Java Modules

In the project  <https://gitlab.vsb.cz/jez04-vyuka/java2/labs/java2lab02v1.git>

### Preparation

Analyze the class `cz.vsb.fei.java2.lab01.dbstore.ScoreRepository` and extract an interface `ScoreStorageInterface` from it,
which will have methods for:
- initializing storage
- saving one or more scores
- loading all `Score` objects
- deleting a `Score`
- stopping storage

The class `ScoreRepository` will implement this new interface.

Create a class `ScoreStorageFactory` that uses the `Singelton` design pattern and creates an instance of
the class `ScoreRepository`, but works with it as a `ScoreStorageInterface`.

### API

Move the new interface `ScoreStorageInterface`, together with the classes `Score` and `ScoreException`, to a separate
Maven project (ScoreApi, ScoreCommon, ScoreBase, ...). In `module-info`, the project must export the package containing the interface and the `Score` class.

The "project" name appears in several places:

- the folder where the project is located
- the Maven artifact name
- the name in pom.xml in the project/name tag
- the module name in module-info.java
- the Java package name where the classes are located

Name everything so that individual projects/artifacts/modules/packages can be easily distinguished.

In the original game project, you must add the new interface project to the dependencies in `pom.xml`

### DB Implementation

Create another new Maven project (ScoreDBImpl, DBConnector, DbRepository, ...) and move
the class `ScoreRepository` into it. The project must have dependencies in `pom.xml` on the project containing
the interface (API) and on the H2 database driver. The project must, in `module-info`,
export the package containing the class `ScoreRepository`. In `module-info`, also use the `provides` directive
to offer the class that implements the `ScoreStorageInterface` interface.

### Integration

In `module-info`, the original game project will declare its use of the `ScoreStorageInterface` interface.
The dependency on the H2 database driver is no longer needed in `pom.xml`, but a dependency on the new project
containing the class `ScoreRepository` (DB Implementation) is required. Modify the class `ScoreStorageFactory` so that it does not directly create an instance
of the class `ScoreRepository`, but uses the class `ServiceLoader` to obtain an instance of a class implementing
the `ScoreStorageInterface` interface.

Create another project, similar to the project containing the class `DBConnctor`, but this time scores will
be saved to a file rather than a database. Add the project as a dependency in the game project.
Now `ServiceLoader` returns a collection of two implementations, and you can choose (for example randomly) which one to use.

![module graph](https://swi.cs.vsb.cz/.imaging/stk/pop/content/dam/jezek/images/java2-lab02.drawio0/jcr:content/java2-lab02.drawio.png.2025-02-24-14-10-31.png)
