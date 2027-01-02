# reform-debian-packages

The build sources for custom Debian packages which end up at https://mntre.com/reform-debian-repo/

To run all the scripts in this repository, the following apt-get command will
install all required dependencies (on Trixie) for you:

    sudo apt --no-install-recommends install curl \
        debhelper debian-archive-keyring debian-keyring devscripts dh-python \
        faketime git kernel-wedge mmdebstrap pristine-tar python3 \
        python3-dacite python3-debian python3-jinja2 quilt reprepro rsync \
        sbuild uidmap unzip

If you are building this on an amd64 box, then you also need to install
binfmt-support, arch-test and qemu-user-static.

You need to have sbuild set up to build packages (including linux). If you have
never set up sbuild before, the easiest way is to set it up to use unshare
mode like this (assuming you run this on the Reform):

    mkdir -p ~/.config/sbuild
    cat << 'END' > ~/.config/sbuild/config.pl
    $chroot_mode = "unshare";
    $unshare_mmdebstrap_keep_tarball = 1;
    $chroot_aliases->{reform} = 'unstable';
    push @{$unshare_mmdebstrap_distro_mangle}, qr/^reform$/, 'unstable';
    1;
    END

# linux

> [!tip]
> Building the kernel will require >8GB free space on your temp directory. Please check before starting the build, especially if you are use a `tmpfs` backed `/tmp`.  
> You may use an alternate temp directory by setting the environment variable `TMPDIR`, e.g. `export TMPDIR=/var/tmp`

To just rebuild the kernel and not the rest, you can run this:

    sh -xc '. ./setup.sh; cd linux; . ./build.sh'

You can also build the kernel of a specific suite by setting `BASESUITE` to the
suite name like `experimental` in this example:

    sh -xc 'BASESUITE=experimental; . ./setup.sh; cd linux; . ./build.sh'

## building linux with a custom patch

The `linux/build.sh` script exists to patch the very complex Debian packaging
of the Linux kernel. In most cases, when you just want to try out a small
change, you don't need that script at all. Instead clone the kernel sources
directly:

    git clone https://source.mnt.re/reform/linux.git

If you already know which kernel version you want to build, you could save a
lot of bandwidth by just performing a shallow clone of the desired branch:

    git clone --branch=mnt-v7.3.3 --single-branch --depth 120 https://source.mnt.re/reform/linux.git

Make sure you have the build dependencies installed:

    apt install gpg gpgv gcc gcc-aarch64-linux-gnu make bc rsync kmod cpio bison flex libelf-dev libssl-dev libdw-dev curl ca-certificates dpkg-dev build-essential debhelper python3

If you are not building on arm64, make sure you have these environment
variables exported:

    export ARCH=arm64
    export CROSS_COMPILE=aarch64-linux-gnu-

For your initial `.config` you can either use the one that Debian used from
(in our example) `/boot/config-7.3.3-mnt-reform-arm64` but that one will
compile everything and the kitchen sink so you can try a more
minimal one from https://source.mnt.re/reform/linux-ci/-/raw/main/config or
by running `make localmodconfig` on the machine where the kernel is supposed
to run.

To build your custom kernel, run:

    make KBUILD_IMAGE=arch/arm64/boot/Image bindeb-pkg -j$(nproc)

The `KBUILD_IMAGE` is only needed for imx8mq. You can omit it if you are
building for another machine.

## bisecting upstream linux

Also refer to:

 - https://kernel-team.pages.debian.net/kernel-handbook/ch-bugs.html#s9.2.1
 - https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/admin-guide/README.rst
 - https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/admin-guide/verify-bugs-and-bisect-regressions.rst

 1. apt-get install git gpg gpgv build-essential bc rsync kmod cpio bison flex libelf-dev libssl-dev debhelper libdw-dev
 2. git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git linux-upstream
 3. git checkout vX.Y # check out the good version
 4. cp /boot/config-X.Y .config # best from a kernel close to the version you are building
 5. apply relevant patches
 5. make olddefconfig # use default values for all differing options between existing .config and current git HEAD
 6. yes '' | make localmodconfig # disable all modules that are not currently loaded for faster build time
 7. make KBUILD_IMAGE=arch/arm64/boot/Image bindeb-pkg -j$(nproc) # imx8mq u-boot requires uncompressed image
 8. apt install ../linux-image-X.Y.deb
 9. test the kernel and then, if it's good: `git bisect good` -- optionally: git revert changed files
 10. repeat steps 5 to 9 with the bad version and then `git bisect bad`
 11. repeat until you find the commit that caused the regression
