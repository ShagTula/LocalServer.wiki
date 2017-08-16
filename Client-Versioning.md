# Client versioning
## Version syntax
Version is `MAJ-MIN-SNAP_PRE`, where `MAJ` is major version, `MIN` is minor version, `SNAP` is snapshot version, `PRE` is prefix. For example, `1-2-0_R` means major version 1, minor version 2, snapshot 0 and this version is release, because `R` prefix
### Prefix table
| Prefix | Meaning |
|:------------- |:-------------:|
| R | Release version, stable |
| S | Staging, mostly stable, but not approved | 
| U | Unstable builds, not tested | 
| N | Nightly builds, highly unstable and built from develop branch with CI utility | 

Server will contains only 1 stable release, unlimited staging and unstable builds, but only 15 nightly builds(for free space economy)

## Server methods
### `/update/versions`
Supports only `GET` method. Return available version comma-separated list. 
Example: `1-2-0_R, 1-2-1_U, 1-2-1212_N, 1-2-1200_N`. Returns only `200 OK` code
### `/update/get?version=$version$`
Supports only `GET` method. Return client application(see client app updating spec) file. `$version$` is version string. Return `404` if version not found, overwise `200`. Range requests are preferable