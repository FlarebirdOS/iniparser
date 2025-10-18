pkgname=iniparser
pkgver=4.2.6
pkgrel=1
pkgdesc="A free stand-alone ini file parsing library written in portable ANSI C"
arch=('x86_64')
url="https://github.com/ndevilla/iniparser"
license=('MIT')
depends=('glibc')
makedepends=(
    'cmake'
    'doxygen'
)
source=(https://github.com/ndevilla/iniparser/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(a0bd370713a744b1fa8ec27bba889ebf9dbd43060ec92e07fbe91fb43e3cb3ac)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_STATIC_LIBS=false
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
