Here are some sample performance numbers for Duperemove v0.11. See [this page for Duperemove v0.10 numbers](https://github.com/markfasheh/duperemove/wiki/Performance-Numbers-for-Duperemove-v0.10)


With this page I want to provide some example performance numbers so users have an idea of what to expect when they run duperemove on non-trivial data sets.

The following tests were run on a Dell Precision T3610 workstation with a copy of `/home` from my workstation rsynced to a fresh btrfs partition. You can find more information about the hardware and software setup [here](https://github.com/markfasheh/duperemove/wiki/Precision-T3610-Info)

The version of duperemove used here is [v0.11beta1](https://github.com/markfasheh/duperemove/tree/v0.11.beta1).

My testing is limited by two technical factors
- the total amount of fast disk space I have available (this is not a cost issue but one of technology and convenience)
- the data needs to be sourced from somewhere (I don't run a data center)

So I do two primary tests to get an idea of how Duperemove is performing with respect to previous versions.

---  DATA BELOW THIS POINT IS IN PROGRESS

## Many files / Mixed data test

This test gives us a decent idea of file scan performance with a non-trivial number of files. There is a low level of duplication in this data set however the files come from a real world source.

There are about 1.1 million files in the data set totally ~720 gigabytes of data. Of those files, duperemove finds 128433 of them to be candidates for deduplication. The data itself is a very mixed set of documents, (source code, papers, etc) and media files (ISO images, music, movies, books).

The first two tests measure performance of the file hash and extent finding steps independent of each other. Finally we do a full combined run with dedupe to get a more realistic test.

### File scan / hash performance

    weyoun2:~ # time duperemove -hr --io-threads=16 --write-hashes=/root/slash-home-pre-dedupe.dup /btrfs/ &> duperemove.log

### Dedupe Performance

    weyoun2:~ # time duperemove -dvh --read-hashes=/root/slash-home-pre-dedupe.dup --io-threads=16 &> duperemove.log

### Full run

We reboot to run with no disk cache present. The numbers until now were just breaking down the first two steps for informational purposes. This is representative of what a user would actually experience if they ran duperemove against this data set. I saved the results to a file to check for errors.

    weyoun2:~ # time -drh --io-threads=16 --hashfile=test.dup /btrfs/ &> full_run.txt

So, for this run, duperemove took about 45 minutes to hash and dedupe around 700 Gigabytes of data. We had a total space savings of around XXXgb.


### Differences from v0.10

## High duplication of data

Compared to our previous test, the data in this test is entirely synthetic. In many ways however this test is far more realistic in terms of what I have learned by talking to users of Duperemove, often via the Duperemove issue tracker.

- filecount
- total size

The data itself is about 40% zeros, with the remaining blocks being filled from a pre-defined rotating pattern, guaranteeing that essentially every block in the data set can be deduped.

### Differences from v0.10

Duperemove v0.10 does not complete this test _in a reasonable amount of time_.