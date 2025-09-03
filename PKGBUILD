pkgname=man-db
pkgver=2.13.1
pkgrel=2
pkgdesc="A utility for reading man pages"
arch=('x86_64')
url="https://www.nongnu.org/man-db/"
license=(
    'GPL-2.0-or-later'
    'GPL-3.0-or-later'
)
depends=(
    'bash'
    'gdbm'
    'glibc'
    'groff'
    'less'
    'libpipeline'
    'libseccomp'
    'zlib'
)
backup=(etc/man_db.conf)
source=(https://download.savannah.gnu.org/releases/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(8afebb6f7eb6bb8542929458841f5c7e6f240e30c86358c1fbcefbea076c87d9)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        --sysconfdir=/etc
        --disable-setuid
        --enable-cache-owner=bin
        --with-browser=/usr/bin/lynx
        --with-vgrind=/usr/bin/vgrind
        --with-grap=/usr/bin/grap
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
