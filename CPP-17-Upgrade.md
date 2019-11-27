## Requirements

- All online servers that automatically pull from git must be updated to g++ 9,
  since C++17 support is not complete in earlier versions.

  Current status:

  - [X] CPO: using g++ 9.2, no chroot
  - [ ] CAO
  - [ ] CDO
  - [ ] CKO
  - [ ] CUE
  - [ ] CBRO
  - [ ] lazy-life.ddo.jp
  - [ ] webzook

- Makefile will need to be edited to select C++17 as the standard.
- There's an in-tree definition of `make_unique` that will need to be removed.

## Checking required glibc and libstdc++ versions

These commands show the required library versions for a given `crawl` binary.

```
objdump -T crawl | sed -n 's/.*GLIBC_2/2/p' | cut -d' ' -f1 | sort -uV | tail -1
objdump -T crawl | sed -n 's/.*GLIBCXX_3/3/p' | cut -d' ' -f1 | sort -uV | tail -1
```

## Viewing the provided glibc and libstdc++ versions

```
objdump -T /usr/lib/x86_64-linux-gnu/libstdc++.so.6 | sed -n 's/.*GLIBCXX_3/3/p' | cut -d' ' -f1 | sort -uV | tail -1
objdump -T /lib/x86_64-linux-gnu/libc.so.6 | sed -n 's/.*GLIBC_2/2/p' | cut -d' ' -f1 | sort -uV | tail -1
```

## Server update process

1) Install and switch to `g++9`:

   These commands are for Xenial. They install the newer version of `g++`
   alongside the old (**TODO**: check this is actually the case), including
   dependencies, the most important of which is `libstdc++6` (**TODO**: ditto).

   **Note:** Due to the `-y`, these commands will not wait for human confirmation.

   ```
   sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && 
   sudo apt-get update -y && 
   sudo apt-get install gcc-9 g++-9 -y && 
   sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 60 --slave /usr/bin/g++ g++ /usr/bin/g++-9 && 
   sudo update-alternatives --config gcc
   ```

2) On a crawl server, games are run in a chroot, and the libraries inside the
   chroot must be updated in addition to the libraries in `/lib`.

   **TODO:** add instructions on how libraries in the chroot should be updated.

### Rollback

Should be as simple as updating the gcc and g++ providers again with:

```
sudo update-alternatives --config gcc
sudo update-alternatives --config g++
```

**TODO:** test this