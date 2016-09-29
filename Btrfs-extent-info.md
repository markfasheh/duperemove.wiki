On this page I intend to write down my understanding of how btrfs handles extents on disk and how they can be re-read to build up enough state to count extent references. Most of this I learned as I worked on two projects - qgroups and btrfs-extent-same.

This document will not go into the delayed ref handling code (but that's all in memory anyhow so we need to understand what's on disk first).

## Required reading


<https://en.wikipedia.org/wiki/Btrfs#Extents> to understand that we have two mechanisms at work here. the `extent-tree` is what is actually holding the extents. Files track their references to extents via `extent data items`. The `extent data items` are kept in leaf nodes of the corresponding fs tree.


## Qgroup scan/rescan

The goal of qgroup rescan is to rebuild the qgroup counters. We do this by visiting every extent in the `extent-tree` and finding all the subvolume roots which point to it. From there the qgroup code can easily figure which extents are exclusive or shared and adjust the counters appropriately. While the qgroup code is concerned with counting roots this is also essentially reference counting our extents.

### The extent tree

- types of refs (including implied)



## btrfs-extent-same / clone ioctls
   - Mostly I will explain my understanding of how the btrfs clone code merges (or doesn't really) extents

## Bookending

The btrfs wiki has information on this