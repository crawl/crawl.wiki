## CPP 17 Upgrade

### Conversion instructions

1. Download the chroot scripts from `source/util/server/`.

  - Please read through these scripts before using them.
  - All scripts accept a `-h` option for help.
  - These scripts will clean the git clone used for builds, and patch a few files.
    You may need to commit any changes to the `dgamelaunch-config` repository before
    running them.

2. Run `install-ubuntu-chroot /home/crawl/DGL.new` to create a new DGL chroot.

Check that the chroot works by running `/home/crawl/DGL.new/enter-chroot`.

3. Run `port-dgl-chroot -o /home/crawl/DGL -n /home/crawl/DGL.new` to configure it.

  This will swap the new chroot into place, moving the old chroot to `DGL.bak`.

4. Run `install-ubuntu-chroot /home/crawl-dev/build-chroot` to create a build chroot.

5. Run `setup-build-chroot` to configure it (the chroot path is hard-coded).

6. Run the `update-trunk` script to ensure that everything works.