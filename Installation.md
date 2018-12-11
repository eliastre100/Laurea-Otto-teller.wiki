# Manual compilation

The project use Gradle as building tool. You can find a embeded version within this repository if you just need to compile it.

```
gradle shadowJar
```

Then import the sql schema inside your database (database.sql)

then simply run the jar crated either using your graphical interface or the command line

```
java -jar build/libs/fi.laurea-1.0-SNAPSHOT-all.jar 
```

**note that you might need to update the database connection information inside the utils/DatabaseProvide.java class**


# Import the project to your IDE

You can also import the project directly into Intellij or Eclipse using gradle as project source.

For intellij simply import the project using gradle.

For Eclipse run the gradle command

```
gradle eclipe
```

which generate an eclipse project then open it within your IDE