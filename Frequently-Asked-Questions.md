## Is there an upper limit to the amount of data duperemove can process?

Aside from cpu time, duperemove needs lots of memory to store block hashes. This can be alleviated by using larger block sizes (every step up in block size halves the number of hashes we need to store).

v0.08 of duperemove was been tested on small numbers of VMS or iso
files (5-10). It can probably scale the number of images higher than that to maybe about 50 or so.

v0.09 of duperemove (in development) can handle much larger sets of data via a better extent search, and better file scan / checksum stage. v0.09 is targeted to dedupe a set of millions of files with a total size in the terabyte range within a reasonable amount of time.

A primary development goal is that future versions of duperemove will handle even larger data sets.

## Why does duperemove not print out all duplicate extents?

Internally duperemove is classifying extents based on various criteria
like length, number of identical extents, etc. The printout we give is
based on the results of that classification.

## How can I find out my space savings after a dedupe?

Duperemove will print out an estimate of the saved space after a dedupe operation for you. It is common for btrfs space reporting to be 'behind' while delayed updates get processed so `df` doesn't always show the most up to date information. Instead, use `btrfs fi df` before and after the dedupe operation to see where the space went.

## Why is the total deduped data report an estimate?

At the moment duperemove can detect that some underlying extents are
shared with other files, but it can not resolve which files those
extents are shared with.

Imagine duperemove is examing a series of files and it notes a shared
data region in one of them. That data could be shared with a file
outside of the series. Since duperemove can't resolve that information
it will account the shared data against our dedupe operation while in
reality, the kernel might deduplicate it further for us.

## Why are my files showing dedupe but my disk space is not shrinking?

This is a little complicated, but it comes down to a feature in Btrfs called bookending. The Btrfs wiki explains this in detail.

Essentially though, the underlying representation of an extent in Btrfs can not be split (with small exception). So sometimes we can end up in a situation where a file extent gets partially deduped (and the extents marked as shared) but the underlying extent item is not freed or truncated.

## Is duperemove safe ? Can it break my data ?

Duperemove do not deduplicate the data itself : it informs the kernel that these extents are the same, and shall be dedupe. 
The kernel recheck the data bit-by-bit, under lock, to prevent parallel access / changes on the target inodes and ensure data integrity & safety.  

This is why duperemove compare data on a hash-basis, without taking care of hash collision. If such a collision is found, duperemove will pass extents to the kernel, that will compare it bit-by-bit.

Thus, except with a kernel bug, dedupe is safe.  

## What is the cost of deduplication ?

Deduplication will lead to an increased fragmentation. The smaller is the blocksize the bigger is the resulting fragmentation & space saving.