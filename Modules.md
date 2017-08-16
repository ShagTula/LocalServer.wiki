# Modules
This page contains all information about modules and it's configurations. It is not useful for you, if you don't want to start the server
## Versioning module
This module provides functionality(logic, http) for Versioning feature
### Configuration
```xml
<module>
    <type>local-storage-versioning</type>
    <name>versioning</name>
    <configuration>
        <folder>./versions/</folder> <!--This folder contains client application versions -->
        <http-server>http-server</http-server> <!-- Server, where http bundle will be added -->
     </configuration>
</module>
```