# Maintainer: Kwimy
pkgname=kwimy-vimix-grub
pkgver=0.0.1
pkgrel=1
pkgdesc="Vimix inspired GRUB theme for Kwimy Linux"
arch=('any')
url="https://github.com/kwimy-os"
license=('custom')
source=()
sha256sums=()

prepare() {
  rm -rf "$srcdir/kwimy-vimix-grub"
  mkdir -p "$srcdir/kwimy-vimix-grub"

  # Copy all files from startdir to srcdir/kwimy-vimix-grub, including hidden ones,
  # but excluding pkg, src, and the PKGBUILD itself to avoid recursion.
  find "$startdir" -maxdepth 1 \
    -not -path "$startdir" \
    -not -name "src" \
    -not -name "pkg" \
    -not -name "PKGBUILD" \
    -not -name "*.pkg.tar.*" \
    -not -name ".SRCINFO" \
    -exec cp -r {} "$srcdir/kwimy-vimix-grub/" \;
}

package() {
  install -d "$pkgdir/usr/share/grub/themes/kwimy-vimix-grub"
  cp -a "$srcdir/kwimy-vimix-grub/theme/." \
    "$pkgdir/usr/share/grub/themes/kwimy-vimix-grub/"

  install -Dm644 "$srcdir/kwimy-vimix-grub/README.md" \
    "$pkgdir/usr/share/kwimy-vimix-grub/README.md"
  install -Dm644 "$srcdir/kwimy-vimix-grub/VERSION" \
    "$pkgdir/usr/share/kwimy-vimix-grub/VERSION"
  install -Dm644 "$srcdir/kwimy-vimix-grub/LICENSE" \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
