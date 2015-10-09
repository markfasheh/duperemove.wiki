_This page is under development_

Here are some sample performance numbers for Duperemove v0.10. See [this page for Duperemove v0.09 numbers](https://github.com/markfasheh/duperemove/wiki/Performance-Numbers-for-Duperemove-v0.09)


With this page I want to provide some example performance numbers so users have an idea of what to expect when they run duperemove on non-trivial data sets.

The following tests were run on a Dell Precision T3610 workstation with a copy of `/home` from my workstation rsynced to a fresh btrfs partition. You can find more information about the hardware and software setup [here](https://github.com/markfasheh/duperemove/wiki/Precision-T3610-Info)

The version of duperemove used here is [v0.10beta4](https://github.com/markfasheh/duperemove/tree/v0.10.beta4).

There are 1151400 files in the data set (about 700 gigabytes of data). Of those files, duperemove finds 1151142 to be hashable. Average size of the files works out to about 700K but the truth is that it's a very mixed set of general user data (dotfiles, dotfile directories, source code, documents) and media files (ISO images, music, movies, books).

The first two tests measure performance of the file hash and extent finding steps independent of each other. Finally we do a full combined run with dedupe to get a more realistic test.

### File scan / hash performance

    weyoun2:~ # time ./duperemove -hr --hash-threads=16 --write-hashes=/root/slash-home-pre-dedupe.dup /btrfs/ &> slash-home-write-hashes.log
    <PLACEHOLDER FILL IN AFTER RUN>

### Find extents performance

    weyoun2:~ # time ./duperemove --read-hashes=/root/slash-home-pre-dedupe.dup &> /dev/null
    <PLACEHOLDER FILL IN AFTER RUN>

### Full run

We reboot to run with no disk cache present. The numbers until now were just breaking down the first two steps for informational purposes. This is representative of what a user would actually experience if they ran duperemove against this data set. I saved the results to a file to check for errors.

    weyoun2:~ # time -drh --hashfile=test.dup /btrfs/ &> full_run.txt
    real    45m32.311s
    user    14m15.198s
    sys     13m24.554s

So, on this hardware duperemove took about 45 minutes to hash and dedupe 700 Gigabytes of data.
