This is preliminary and just some notes.

- Obviously we want a list of tests and benchmarks.
  - [x] duperemove-tests is an extremely basic start
  - [x] Update the performance page on wiki
  - [x] If time, add block dedupe performance (use block dedupe file set from duperemove-tests)

- Go through all documentation
  - [x] update every option that was added removed or changed.
  - [x] review which set of options should be in the duperemove.c usage() text
  - [x] For next release, rewrite intro and usage examples to heavily feature hashfiles.
  - [x] Add a usage section to the man page (can be same as part of the readme). Update the examples:
      - [x] Using a hashfile
         - [x] adding files to it
         - [x] show that we can dedupe at any time, can run '-d' without file list argument.
         - [ ] listing files in it ('-L')  *(on 2nd thought this seems self-explanatory)*
         - [ ] remove files from it ('-R') *(on 2nd thought this seems self-explanatory)*
         - [x] demonstrate that we can ctrl-C after csum stage and restart with same hashfile
      - [x] fdupes mode
      - [x] block dedupe
  - [x] Update/add a common issues portion to the docs, mine the issues section for this
  - [x] Add information in FAQ about memory usage
      - [x] how to estimate total memory that will be taken by each duplicate block (sizeof(struct file_block) * how many dupe blocks we find)
  - [x] put some pointers to the wiki in the documentation
  