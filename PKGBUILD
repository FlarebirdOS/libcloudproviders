pkgname=libcloudproviders
pkgver=0.3.6
pkgrel=1
pkgdesc="DBus API that allows cloud storage sync clients to expose their services"
arch=('x86_64')
url="https://gitlab.gnome.org/World/libcloudproviders"
license=('LGPL-3.0-or-later')
depends=('glib2')
makedepends=(
    'glib2-devel'
    'gobject-introspection'
    'meson'
    'vala'
)
source=(https://download.gnome.org/sources/libcloudproviders/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(3b75110b3a4fdef4c5c5a440e48701fe054d2ae061d156c89136bb5ba05e74b7)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
