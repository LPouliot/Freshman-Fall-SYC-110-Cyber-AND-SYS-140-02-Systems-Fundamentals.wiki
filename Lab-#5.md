# Hard Drives
## Link to lab work
[Pouliot_SYS140_RAM_Access](https://docs.google.com/document/d/1M4Yfxq-hcIpHk-o7AV2RPAQ8uKk0TW06/edit#heading=h.gjdgxs)
***
## Summary 
This Lab focused on disk drives and different types of storage technology. This paper goes over SSD drives, Cache, track, cylinder, sector, cluster, cloud storage, SAN v NAS, fragmentation/defragmentation, and then it asks to look through three different SATA models. 
*** 

## Assignment Purpose:
In this lab, you will obtain some additional knowledge on storage technology, and the associated differences. 
***
## Questions:
***
### Please provide some (at least three) of the details of the disk drive in your computer, and explain what these details mean.  You will have to find the disk drive in your computer, and you may have to research that particular model on the Internet.  Refer to your notes to pluck out some details about hard drives that you learned. (3 points)

- Local disk: C: NTFS (file system)
- Data Drive: E:  NTFS (file system)
- SANDISK X400 128GB M.2 2280 SATA 3 6GB/S SSD Solid State Drive SD8SN8U-128G-1002, A type of SSD that my computer uses that is decent enough and performs well for what I need, which isn’t much.    
***
### As it refers to hard disk drives: what is a track, cylinder, sector, and cluster? (2 points)

- A cluster is the smallest amount of space reserved for one file and is made up of a specific number of sectors.
- The sector is a track that is separated into sectors, which is the certain divided into smaller parts. Each sector normally stores 512 bytes of data.
- A cylinder is a magnetic hard drive surface that is metallic and has concentric circles called a track. One corresponding track on all surfaces of a hard drive is a cylinder. (Ex: cylinder 0 consists of all track 0’s). A cylinder is the same track on all platters. 
***
### Some disk drives have cache. What is the reason for this? (1 point)

- Cache can help the speed and performance of the computer by acting as the temporary memory space while the hard drive reads and writes data to the more permanent storage. It acts like a buffer so the hard drive can catch up.  ]
***
### Go to Newegg.com and look up some of the internal drives offered by Western Digital. Pick 3 SATA models and describe the specifications of the model you selected.  (2 points per model)
### What type of drive is it?  
### What is the capacity?  
### What is the speed?  
### How much cache does the drive have? 

> _What type of drive is it?  HP S650 1.92TB 2.5 Inch SSD SATA III 3D NAND PC Internal Solid State Drive._

> _What is the capacity? 1920 GB / 1.92 TB_

> _What is the speed? 560 MB/s_

> _How much cache does the drive have? SLC Cache (for SSD) _


_What type of drive is it?  Neo Forza NFS01 2.5" 480GB 3D TLC SATA III High Read, 510MB/s Write Internal Solid State Drive(SSD)_

_What is the capacity? 480GB_

_What is the speed?  Up to 560 MB/s_

_How much cache does the drive have?  SLC Cache (for SSD)_


> _What type of drive is it? WD Blue 2TB Desktop Hard Disk Drive - 7200 RPM SATA 6Gb/s 256MB Cache 3.5 Inch_

> _What is the capacity? 2TB_

> _What is the speed? 7200 RPM (revolutions per minute) _

> _How much cache does the drive have? 256MB_
***

***
### What is an SSD Drive?  What are the advantages of using an SSD Disk Drive? Compare and contrast 2 models from separate manufacturers (one from each of similar size).  Make sure you do a feature-to-feature comparison using drives of the same size. (4 points)
Some examples of features are speed, storage capacity (aka size of the drive), etc.  Refer to your Notes from the SSD drive video to refresh on features of an SSD drive.

- SSD uses flash memory for low heat producing, reliable, quiet, secure, long-lasting, and fast. They are installed as internal or external units. They are also used when there are extreme temperatures or when the drive might be jolted and in conjunction with mechanical hard drive storage. 

> _What type of drive is it? SAMSUNG 980 PRO M.2 2280 1TB PCI-Express Gen 4.0 x4, NVMe 1.3c Samsung V-NAND 3-bit MLC Internal Solid State Drive (SSD)_

> _What is the capacity? 1TB_

> _What is the speed?  Up to 7000 MB/s _

> _How much cache does the drive have? 1GB LPDDR4_


_What type of drive is it? SAMSUNG 980 PRO M.2 2280 1TB PCI-Express Gen 4.0 x4, NVMe 1.3c Samsung V-NAND 3-bit MLC Internal Solid State Drive (SSD)_

_What is the capacity? 1TB_

_What is the speed? Up to 7000 MB/s_

_How much cache does the drive have? Samsung 1GB Low Power DDR4 SDRAM_
***
### There are numerous Personal Cloud Solutions (Dropbox, Google Drive, available to provide various amounts of disk storage to the “world”.  Briefly explain the advantages/disadvantages of using cloud storage.  Describe two personal cloud solutions after a brief investigation. (4 points)

There are multiple pros and cons of having cloud storage. First, the pros will be listed. Cloud storage has DR, or disaster recovery. There is less risk of system failure as all of the data is stored and backup on a different device so there is no need to backup on a personal device. The cost for pay for the amount of storage needed is reasonable and it is easy to expand if more is needed. This also eliminates the need to pay for software licenses and updates since this is all included in the monthly price. The security of cloud storage firms typically offers a good security plan for small businesses and it offers password-protected data storage. There are some cons to cloud storage, such as the lack of total control. There is no control to set up and take charge of the data storage, which will be harder for larger companies that have complex storage needs. It is also more difficult to manage as it is harder to migrate to a different storage provider and all of this requires internet or else none of it works. Security and privacy can also be an issue since the provider could be handing the private information to a third party. Make sure to search the cloud provider and what they do with the data before signing up and paying for anything, along with making sure there is a strong internet connection. 
***
### Briefly describe the difference between SAN and NAS. (1 point)

They both were made to help the problem of storing data available to multiple users all at the same time. NAS is a single-storage device that uses ethernet and is pretty inexpensive. SAN is a tightly connected network of multiple devices and is way more complex and expensive to set up. The biggest difference between these two is how NAS devices deliver shared storage as network mounts while SAN-connected disks appear to the user as local drives. 
***
### Explain fragmentation/defragmentation as it pertains to disk drives. (1 point)

- When a file size of a file is more than it was before the system fetched it for editing,  it needed to be fragmented. The file is broken down into parts and is stored in different locations in the storage area.  The structure of the file system is the reason why fragmentation of files occurs. It does take time to find and collect the fragmented files if they wanted to be accessed. 

- Defragmentation collects all of the fragmented parts of a file and stores these in contiguous storage locations. It is the reverse of fragmentation, as it is collecting all of the fragments and piecing them together instead of taking them apart.
