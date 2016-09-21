# Duperemove Design
## 3-steps of operation
Duperemove has 3 primary phases of operation, each of which feeds data into the next. Almost all duperemove command line options either change which steps are executed or alter the behavior of a specific step.

Every stage of duperemove is highly threaded.

## Hashfiles


### Checksum phase
#### Description
**TODO: Describe how add_file() works, and how we resolve from the db which files to checksum**

In this phase, duperemove will compute hashes for the dataset. The file list for hashing is taken from the command line and the hashfile, if an existing one is provided. Each file is read in *blocksize* chunks, each of which is checksumed and inserted into a database. If a hashfile is provided, duperemove will only compute hashes for those files which have changed since the last time a scan was run.
#### Options
This phase is affected by these optional options: "--hashfile=", "-b size", "-r", "--io-threads=N", "--lookup-extents=[yes|no]".  
This phase **requires** a list of objects.
#### Phase results
After this phase, duperemove is able to look at similar data. Data structures which contains hashes and files information are stored in memory by default, ready for phase #2.  
This phase can be bypassed to speed up subsequent execution on the same dataset.  
To do this, see the "--hashes=hashfile" switch.
#### CPU / memory / disk usage
  * High I/O usage - mostly streaming reads.
  * Moderate CPU power for block hashing. However, reading files shall be the bottleneck.

#### Key data structures and functions
    struct filerec

    csum_whole_file()


### Find-dupes phase
#### Description
This phase uses hash-file maps from #1 to create lists of duplicate extents.  
From hashes, duperemove extracts a list of files that holds the same data.  
For all these files, a list of extents are created and compared with others to create a duplicate extents list.
#### CPU / memory / disk usage
  * No dis consumption.
  * __This is not up to date Few more memory to store dupes extents list. This amount is negligible compared to #1.__
  * CPU intensive and can use as many cores as are available. Hyperthreading will hurt performance so we halve the number of used cores in that case.

### Deduplication phase (btrfs only)
#### Description
This last phase actually do the data deduplication.  
For each dupes extents list found in #2, a structure is prepared and pass to the kernel via ioctl.  
Extents are looked up to get some statistics there.
#### Options
To run this phase, you must set the "-d" switch.  
See "--read-hashes=hashfile" if you want to bypass #1.
#### CPU / memory / disk usage
  * Few disk, as the kernel will read duplicates extents to check data sanity bit by bit.
  * No more memory.
  * Lot of CPU power in kernel space, single threaded like #2.