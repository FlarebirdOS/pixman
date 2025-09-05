pkgname=pixman
pkgver=0.46.4
pkgrel=1
pkgdesc="The pixel-manipulation library for X and cairo"
arch=('x86_64')
url="https://cgit.freedesktop.org/pixman/"
license=('MIT')
depends=('glibc')
makedepends=(
    'meson'
    'libpng'
)
source=(https://www.cairographics.org/releases/${pkgname}-${pkgver}.tar.gz)
sha256sums=(d09c44ebc3bd5bee7021c79f922fe8fb2fb57f7320f55e97ff9914d2346a591c)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D gtk=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
