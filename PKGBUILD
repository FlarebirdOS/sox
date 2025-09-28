pkgname=sox
pkgver=14.6.0.4
pkgrel=1
pkgdesc="The Swiss Army knife of sound processing tools"
arch=('x86_64')
url="https://codeberg.org/sox_ng/sox_ng"
license=('GPL-2.0-only')
depends=(
    'ffmpeg'
    'file'
    'gcc-libs'
    'gsm'
    'libao'
    'libid3tag'
    'libmad'
    'libpng'
    'libtool'
    'opusfile'
    'twolame'
    'wavpack'
    'zlib'
)
makedepends=(
    'alsa-lib'
    'autoconf-archive'
    'flac'
    'git'
    'lame'
    'libpulse'
    'libsndfile'
    'libvorbis'
    'opencore-amr'
)
source=(git+https://codeberg.org/sox_ng/sox_ng.git#tag=sox_ng-${pkgver}
    fix-install-dir.patch)
sha256sums=(1af4af4aecc6505a877887e9e53f88b59379cb45066fea6f3649372f95f7c01a
    f90ef9c7e1cfd13471ce68d6b7976945141cd8aa4fef9ac03a6b007331aab1cb)

prepare() {
    cd sox_ng

    patch -Np1 -i ${srcdir}/fix-install-dir.patch

    autoreconf -vfi
}

build() {
    cd sox_ng

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --enable-replace
        --with-distro="Flarebird Linux"
        --with-ffmpeg
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make all
}

package() {
    cd sox_ng

    make DESTDIR=${pkgdir} install
}
