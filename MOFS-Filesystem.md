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
| 38 | 1 | Media descriptor |
| 39 | 482 | Reserved bytes |

Also about media descriptor: 0 - Hard Drive, 1 - Removable CD, 2 - Other Removable Storage Device, 3 - Unknown

### Directory Entry:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 255 | Name |
| 255 | 1 | Type |
| 256 | 8 | Size |
| 264 | 1 | Permissions |
| 273 | 8 | Metadata block sector |

### Metadata Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 255 | Parent directory name |
| 255 | 8 | Version |
| 263 | 8 | Creation date |
| 271 | 8 | Last modification date |
| 279 | 8 | Last access date |
| 287 | 8 | Data block cluster |
| 295 | 8 | Data block count |
| 303 | 8 | Directory entry sector |

### First Allocated Data Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 8 | Id |
| 8 | 8 | Metadata sector |
| 16 | 4072 | Data |
| 4088 | 8 | Next data block cluster |

### Extended Data Block:
| Offset | Size in bytes | Field |
| ------ |:-------------:| -----:|
| 0 | 8 | OriginId |
| 8 | 4080 | Data |
| 4088 | 8 | Next data block cluster |
