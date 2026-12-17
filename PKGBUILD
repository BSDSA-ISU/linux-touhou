# Maintainer: Ali Houraisan <AliKomeiji@gmail.com>
# Contributor: KoishiMyBeloved <cyrustroy.c.bazar@isu.edu.ph>

pkgname=linux-koishi-git
pkgver=6.18.68.r1797243392.ga3c82e3f4
pkgrel=1
pkgdesc="Linux kernel made with koishi power"
arch=('x86_64')
url="https://kernel.org/"
license=('GPL-2.0-only')
depends=('glibc')
replaces=('linux-hoshino' 'linux-koishi')
makedepends=('git' 'coreutils' 'base-devel' 'bc' 'kmod' 'libelf' 'libcap' 'ninja' 'python' 'pahole' 'pacman')
optdepends=(
    'coreutils: simple Linux tools functionality.'
    'sway: best simple waylander experience'
    'mkinitcpio: Modular initramfs image creation utility'
)
_branch="linux-6.18.y"
_remote="https://kernel.googlesource.com/pub/scm/linux/kernel/git/stable/linux"
install=linux.install
provides=('koishi' 'modules' 'linux-koishi')
conflicts=('linux-kyouko' 'linux-koishi')

pkgver() {
    cd "$srcdir"
    printf "%s.r%s.g%s" \
        "$(make -s kernelversion)" \
        "$(git show -s --format=%ct HEAD)" \
        "$(git rev-parse --short HEAD)"
}

prepare() {
    if [ ! -d "$srcdir/.git" ]; then
        git clone \
            --depth 1 \
            --single-branch \
            --branch "$_branch" \
            "$_remote" \
            "$srcdir"
    else
        cd "$srcdir"
        git fetch --depth 1 origin "$_branch"
        git reset --hard "origin/$_branch"
    fi

    cd "$srcdir"
    echo "Using this kernel's default config"
    zcat /proc/config.gz > .config
    echo "Finalize or configure it..."
    make menuconfig
}

build() {
    cd "$srcdir"
    rm -rvf *.tar*
    make -j"$(nproc)" tar-pkg
}

package() {
    tar -xvf "$srcdir/"*.tar -C "$pkgdir"
    mv -v "$pkgdir"/boot/vmlinux* "$pkgdir/boot/vmlinux-koishi" || true
    mv -v "$pkgdir"/boot/System.* "$pkgdir/boot/System.map-koishi" || true
    mv -v "$pkgdir"/boot/config* "$pkgdir/boot/config-koishi" || true
    mv -v "$pkgdir"/boot/vmlinuz* "$pkgdir/boot/vmlinuz-koishi" || true
    mkdir -p "$pkgdir/usr"
    mv -v "$pkgdir/lib" "$pkgdir/usr/lib"
    mkdir -p "$pkgdir/etc/mkinitcpio.d/"
    cp -rvf "$startdir/package.preset" "$pkgdir/etc/mkinitcpio.d/linux-koishi.preset"
}
