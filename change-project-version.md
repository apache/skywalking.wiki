## Why?
If you are a sky-walking developer, for several reasons, such as iteration, release hot-fix, you need to change project version.

## How?
* First, change version(`<version>2.0-2016</version>`) in `pom.xml`, which exists in sky-walking root folder.

* Then, execute maven command
```shell
> mvn -N versions:update-child-modules -DgenerateBackupPoms=false
```