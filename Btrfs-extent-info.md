On this page I intend to write down my understanding of how btrfs handles extents on disk and how they can be re-read to build up enough state to count extent references. Most of this I learned as I worked on two projects:

- Btrfs qgroups, in particular the scan code in btrfs-progs
   - This allows us to build up enough state from disk to figure out what tree roots reference any given extent (and from there getting a count is easy)

- btrfs-extent-same / duperemove
   - Mostly I will explain my understanding of how the btrfs clone code merges (or doesn't really) extents

