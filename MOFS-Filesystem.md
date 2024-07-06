MOFS(MeteorOS Filesystem) is my OS's custom filesystem that is not bootable and it's created only for storage purposes and it features this aspects:
* Superclusters - it's a pair of 8 normal clusters
* Journaling - will be added soon

Cons:
* It works only on CosmosOS and not designed to run on another systems,
* The filesystem is too complex to understand, it's possible to understand how it works but it's very hard and needs a lot of time,

### Storage Information Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 4 | OEM |
| 4 | 1 | Sectors per cluster |
| 6 | 8 | Total sectors |
| 14 | 8 | Total clusters |
| 30 | 8 | Root entries count |

### Directory Entry:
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
| 297 | 8 | Metadata block cluster |

### Metadata Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 255 | Parent directory name |
| 255 | 8 | Version |
| 263 | 8 | Data block start offset |
| 271 | 8 | Data block cluster |
| 279 | 8 | Data block size |
| 287 | 8 | Data block count |
| 295 | 8 | Directory entry start offset |
| 303 | 8 | Directory entry cluster |
| 311 | 1 | Allocation type(0 - Small, 1 - Large) |

### First Allocated Data Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 8 | Metadata start offset |
| 8 | 8 | Metadata cluster |
| 16 | 4064 | Data |
| 4080 | 8 | Data cluster |
| 4088 | 8 | Data offset |

### Extended Data Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 4080 | Data |
| 4080 | 8 | Next data block cluster |
| 4088 | 8 | Next data block start offset |
