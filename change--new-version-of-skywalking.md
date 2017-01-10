# How to publish new version of skywalking

## Change Version
Change the pom.xml that the main project of skywalking.<br/>
**pom.xml**:<br/>
<del><version>2.0-2016</version></del>
<version>2.1-2017</version>


## Execute maven commands
execute the following maven commands.
```
# mvn -N versions:update-child-modules -DgenerateBackupPoms=false
```