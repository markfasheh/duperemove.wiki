On this page I intend to write down my understanding of how btrfs handles extents on disk and how they can be re-read to build up enough state to count extent references. Most of this I learned as I worked on two projects - qgroups and btrfs-extent-same.

This document will not go into the delayed ref handling code (but that's all in memory anyhow so we need to understand what's on disk first).

## Required reading


<https://en.wikipedia.org/wiki/Btrfs#Extents> to understand that we have two mechanisms at work here. the `extent-tree` is what is actually holding the extents. Files track their references to extents via `extent data items`. The `extent data items` are kept in leaf nodes of the corresponding fs tree.


## Qgroup scan/rescan

The goal of qgroup rescan is to rebuild the qgroup counters. We do this by visiting every extent in the `extent-tree` and finding all the subvolume roots which point to it. From there the qgroup code can easily figure which extents are exclusive or shared and adjust the counters appropriately. While the qgroup code is concerned with counting roots this is also essentially reference counting our extents.

### The extent tree

The extent tree contains a few different item types depending on what the extent is used for. The ones we are concerned with are `BTRFS_EXTENT_ITEM_KEY` and `BTRFS_METADATA_ITEM_KEY` which point to data and metadata extents, respectively.

Aside from pointing to the data on disk, the extent tree items keep limited information on the number of refs and at least one backref pointer. A backref points to a either a tree root or a parent tree node (depending on type, more on that below).

We call the backrefs that are bundled in the extent item `inline refs` - see `struct btrfs_extent_inline_ref` and `struct btrfs_extent_data_ref` for the specifics of each structure.

In addition to inline refs, there are `keyed refs` which hold the same type of information but are stored within their own items inside the extent tree. Tree ordering ensures that keyed refs always come after the inline extent reference.

References (whether inline or keyed) have one of the following keys depending on the ref type and the extent type (data or metadata) - `BTRFS_TREE_BLOCK_REF_KEY`, `BTRFS_EXTENT_DATA_REF_KEY`, `BTRFS_SHARED_DATA_REF_KEY` and `BTRFS_SHARED_BLOCK_REF_KEY`

The key type informs us as to what sort of information is stored. `BTRFS_TREE_BLOCK_REF_KEY` and `BTRFS_EXTENT_DATA_REF_KEY` contain a direct pointer to a root node - we can call these `direct refs`. `BTRFS_SHARED_DATA_REF_KEY` and `BTRFS_SHARED_BLOCK_REF_KEY` contain a pointer to a parent tree block - these are _indirect refs_ which have to be resolved.

#### Resolving an indirect ref



#### Qgroup rescan algorithm

For setup, we find all the roots and allocate some tracking objects for each one.

Next is a straight-forward walk of the extent tree. For each extent ref (whether from a key or inline) we allocate a ref object. If the ref is a _direct ref_, we know it can immediately be added to a root (though the code doesn't do this). We store all refs, and resolve the indirect refs later.



## btrfs-extent-same / clone ioctls
   - Mostly I will explain my understanding of how the btrfs clone code merges (or doesn't really) extents

## Bookending

The btrfs wiki has information on this