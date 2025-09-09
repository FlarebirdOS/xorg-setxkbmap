pkgname=xorg-setxkbmap
pkgver=1.3.4
pkgrel=1
pkgdesc="Set the keyboard using the X Keyboard Extension"
arch=('x86_64')
url='https://xorg.freedesktop.org/'
license=('HPND')
groups=('xorg-apps' 'xorg')
depends=(
    'libxkbfile'
    'libxrandr'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(be8d8554d40e981d1b93b5ff82497c9ad2259f59f675b38f1b5e84624c07fade)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
