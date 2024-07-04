MOFS(MeteorOS Filesystem) is my OS's custom filesystem that is not bootable and it's created only for storage purposes and it features this aspects:
* Superclusters - it's a pair of 8 normal clusters
* Journaling - will be added soon
* Dynamic cluster shifting - if directory's or file's cluster is filled with data and it needs to extend itself then if there's an used cluster infront of it's cluster then it will move this cluster away dynamically and will change offsets in corresponding directory entries

Cons:
* It works only on CosmosOS and not designed to run on another systems,
* The filesystem is too complex to understand, it's possible to understand how it works but it's very hard and needs a lot of time,

This is it's bootsector:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 4 | OEM |
| 4 | 1 | Sectors per cluster |
| 5 | 1 | Clusters per supercluster |
| 6 | 8 | Total sectors |
| 14 | 8 | Total clusters |
| 22 | 8 | Total super clusters |
| 30 | 8 | Root entries count |

This is it's directory entries structure:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 255 | Name |
| 255 | 1 | Type |
| 256 | 8 | Size |
| 264 | 1 | Permissions |
| 265 | 8 | Creation date |
| 273 | 8 | Last modification date |
| 281 | 8 | Last access date |
| 289 | 8 | Metadata block offset |

This is it's metadata block structure:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 255 | Parent directory name |
| 255 | 8 | Version |
| 263 | 8 | Data block start offset |
| 271 | 8 | Data block size |
| 279 | 8 | Data block count |
| 287 | 8 | Directory entry start offset |
| 295 | 1 | Allocation type(0 - Small, 1 - Large) |

This is it's data block structure:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 8 | Metadata start offset |
| 8 | Depends on data size and clusters allocated for data but ends at data block validation signature | Data |