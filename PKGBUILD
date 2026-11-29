# PKGBUILD for local builds from a git checkout.
#
# Run makepkg from the repository root: package() installs straight from the
# working copy (../, relative to $srcdir), so there is no source array. This
# cannot work on the Open Build Service, whose build VM has no working copy;
# use arch/PKGBUILD there. Keep the two in sync.

# Maintainer: Adrian <adrian@mxlinux.org>
pkgname=quark-splash-dark
pkgver=20.7.1
pkgrel=1
pkgdesc="QuarksSplash for Plasma KDE"
arch=('any')
url="https://github.com/adrianmx/QuarksSplashDark"
license=('GPL-2.0-or-later')
depends=('plasma-workspace')
source=()

package() {
    # Install metadata
    install -Dm644 ../metadata.desktop "$pkgdir/usr/share/plasma/look-and-feel/QuarksSplashDark/metadata.desktop"

    # Install contents
    cp -r ../contents "$pkgdir/usr/share/plasma/look-and-feel/QuarksSplashDark/"
}
