# Duperemove Design
## 3-steps of operation
Duperemove has 3 primary phases of operation, each of which feeds data into the next. Almost all duperemove command line options either change which steps are executed or alter the behavior of a specific step.

Every stage of duperemove is highly threaded.

## Hashfiles

Hashfiles are essentially sqlite3 database files with 3 tables, `config`, `files` and `hashes`.


If no hashfile option is specified, duperemove uses an in-memory sqlite database and otherwise proceeds as though the --hashfile option was given on the command line. Here is the database schema as of v0.11:

    $ echo .schema | sqlite3 testing.dup
    CREATE TABLE config(keyname TEXT PRIMARY KEY NOT NULL, keyval BLOB);
    CREATE TABLE files(filename TEXT PRIMARY KEY NOT NULL, ino INTEGER, subvol INTEGER, size INTEGER, blocks INTEGER, mtime INTEGER, dedupe_seq INTEGER);
    CREATE TABLE hashes(digest BLOB KEY NOT NULL, ino INTEGER, subvol INTEGER, loff INTEGER, flags INTEGER);
    CREATE INDEX idx_digest on hashes(digest);
    CREATE INDEX idx_hashes_inosub on hashes(ino, subvol);
    CREATE INDEX idx_inosub on files(ino, subvol);

Each index will reduce write performance considerably so we must be careful when adding them to be sure they're an overall win.

### Checksum phase
#### Description
**TODO: Describe how add_file() works, and how we resolve from the db which files to checksum**

In this phase, duperemove will compute hashes for the dataset. The file list for hashing is taken from the command line and the hashfile, if an existing one is provided. Each file is read in *blocksize* chunks, each of which is checksumed and inserted directly into a database. If a hashfile is provided, duperemove will only compute hashes for those files which have changed since the last time a scan was run.

After writing our hashes to the database, we 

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
  * Memory usage will be around 1 `struct file_block` per duplicated block in our data set

#### Key data structures and functions
    struct filerec

    csum_whole_file()

    struct file_block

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