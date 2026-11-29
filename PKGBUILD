# Maintainer: Adrian <adrian@mxlinux.org>

pkgname=quark-splash-dark
source=()
pkgver=20.7.1
pkgrel=1
pkgdesc="QuarksSplash for Plasma KDE"
arch=('any')
url="https://github.com/adrianmx/QuarksSplashDark"
license=('GPLv2+')

package() {
    # Install metadata
    install -Dm644 ../metadata.desktop "$pkgdir/usr/share/plasma/look-and-feel/QuarksSplashDark/metadata.desktop"

    # Install contents
    cp -r ../contents "$pkgdir/usr/share/plasma/look-and-feel/QuarksSplashDark/"
}
