## Requirements

- All online servers that automatically pull from git must be updated to g++ 9,
  since C++17 support is not complete in earlier versions.

  Current status:

  - [X] CPO: using g++ 9.2, no chroot
  - [ ] CAO: debian 7 wheezy, gcc 4.7.2
  - [ ] CDO: debian 8 jessie, gcc 4.9.2
  - [ ] CKO: debian 9 stretch, gcc 6.3.0
  - [ ] CUE: unknown distro, gcc 6.3.0
  - [ ] CBRO: apparently ubuntu 12.04 precise LTS, gcc 4.7.3
  - [ ] lazy-life.ddo.jp: apparently ubuntu 16.04 xenial LTS, gcc 5.5.0
  - [ ] webzook: apparently ubuntu 14.04 trusty LTS, gcc 5.4.1

- Code changes (these are easy):
   - Makefile will need to be edited to select C++17 as the standard.
   - There's an in-tree definition of `make_unique` that will need to be removed.


## Server update process

You may want to stop automated trunk builds while you do this.

Estimated time required: around 10 minutes.

1) Install `g++9` in the chroot.

   _This step can be skipped if your server does not have a chroot._

   This is done first so that in case upgrading fails you are not left with a
   chroot with an outdated `libstdc++6`, which would prevent new games from
   starting.

   These commands are for Ubuntu 12.04--18.04, tested on 16.04.
   **TODO:** other server distros?

   Run these commands as root.

   **Note:** Due to the `-y`, these and subsequent commands will not wait for human
   confirmation.

   ```
   chroot /home/crawl/DGL/
   add-apt-repository ppa:ubuntu-toolchain-r/test -y && 
   apt-get update -y && 
   apt-get install gcc-9 g++-9 -y
   ```
   
   Although the compiler is not used inside the chroot, this will pull in the
   updated `libstdc++6` required.

   **Note:** If you are unable to update due to held packages, it may be caused
   by the chroot's default sources being limited. You may wish to synchronize
   entries in the chroot's `/etc/apt/sources.list` with those in the corresponding
   file outside the chroot.

2) Install and switch to `g++9`:

   With the chroot libraries updated, the compiler outside the chroot can now be
   updated.

   These commands are for Ubuntu 12.04--18.04, tested on 16.04.
   They install `g++` 9
   alongside the distribution-provided version (5 on Xenial), including
   dependencies, the most important of which is `libstdc++6`.

   ```
   add-apt-repository ppa:ubuntu-toolchain-r/test -y && 
   apt-get update -y && 
   apt-get install gcc-9 g++-9 -y
   ```

   At this point, `/usr/bin/gcc` should be a symbolic link to `/usr/bin/gcc-5`. 
   Likewise, `/usr/bin/g++` should be a symbolic link to `/usr/bin/g++-5`.  You
   can update them both manually to point to `gcc-9` and `g++-9` respectively,
   or you can use `update-alternatives`. The following commands tie the versions
   of `gcc` and  `g++` together, so that both are updated in tandem.

   **Note:** on a standard server setup, the Makefile will use
   `x86_64-linux-gnu-gcc` and `x86_64-linux-gnu-g++` to compile, instead of
   `gcc` and `g++`. You'll therefore need to update these symbolic links as
   well, which the command below does. If your server uses a different set of
   symbolic links (unlikely) you'll need to adjust this command accordingly.

   ```
   update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 50 \
       --slave /usr/bin/g++ g++ /usr/bin/g++-5 \
       --slave /usr/bin/x86_64-linux-gnu-gcc x86_64-linux-gnu-gcc /usr/bin/x86_64-linux-gnu-gcc-5 \
       --slave /usr/bin/x86_64-linux-gnu-g++ x86_64-linux-gnu-g++ /usr/bin/x86_64-linux-gnu-g++-5 \
       &&
   update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 90 \
       --slave /usr/bin/g++ g++ /usr/bin/g++-9 \
       --slave /usr/bin/x86_64-linux-gnu-gcc x86_64-linux-gnu-gcc /usr/bin/x86_64-linux-gnu-gcc-9 \
       --slave /usr/bin/x86_64-linux-gnu-g++ x86_64-linux-gnu-g++ /usr/bin/x86_64-linux-gnu-g++-9 \
       &&
   update-alternatives --config gcc
   ```

   Choose _gcc 9, manual mode_ at the prompt. To switch back, run
   `update-alternatives --config gcc` again, and choose _gcc 5, manual mode_.

   **WARNING:** apart from the links in the above command `g++`/`gcc` 5/9 may also
   provide many more tools (e.g. `x86_64-linux-gnu-gcov`); since they are not
   included in the set of `--slave` options, they **won't** be changed when you
   run `update-alternatives --config gcc`; i.e. `x86_64-linux-gnu-gcov` will
   always point to gcc 5's `gcov`. If your server uses any other compiler-provied
   binaries, you probably want to add them to the above commands.

## Checking crawl binary and standard library compatibility

This shouldn't be necessary, but is included for completion.

If `objdump` is not found, you may need to install the `binutils` package.

### Checking required glibc and libstdc++ versions

These commands show the required library versions for a given `crawl` binary.

```
objdump -T crawl | sed -n 's/.*GLIBC_2/2/p' | cut -d' ' -f1 | sort -uV | tail -1
objdump -T crawl | sed -n 's/.*GLIBCXX_3/3/p' | cut -d' ' -f1 | sort -uV | tail -1
```

### Viewing the provided glibc and libstdc++ versions

```
objdump -T /usr/lib/x86_64-linux-gnu/libstdc++.so.6 | sed -n 's/.*GLIBCXX_3/3/p' | cut -d' ' -f1 | sort -uV | tail -1
objdump -T /lib/x86_64-linux-gnu/libc.so.6 | sed -n 's/.*GLIBC_2/2/p' | cut -d' ' -f1 | sort -uV | tail -1
```