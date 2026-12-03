# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream. Tidak memakai debtap dan tidak build dari source.

pkgname=whatrust-bin
pkgver=0.7.1
pkgrel=1
pkgdesc='Lightweight, open-source WhatsApp Web desktop client built with Rust + Tauri (repack dari .deb resmi whatRust)'
arch=('x86_64')
url='https://github.com/karem505/whatRust'
license=('MIT')
provides=('whatrust')
conflicts=('whatrust' 'what-rust')
depends=(
  'gtk3'
  'webkit2gtk-4.1'
  'libsoup3'
  'libayatana-appindicator'
  'dbus'
  'glib-networking'
  'xdg-utils'
  'hicolor-icon-theme'
)
optdepends=(
  'gst-plugins-good: pemutaran audio dan video di WebKitGTK'
  'gst-plugins-bad: dukungan codec media tambahan'
  'polkit: dukungan aksi polkit desktop'
)
options=('!strip' '!debug')
noextract=("whatRust_${pkgver}_amd64.deb")
source=(
  "whatRust_${pkgver}_amd64.deb::https://github.com/karem505/whatRust/releases/download/v${pkgver}/whatRust_${pkgver}_amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/karem505/whatRust/v${pkgver}/LICENSE"
)
sha256sums=(
  '1deee9053da49209659e8d6f966e106672fbd850ff27a9a20e8f4d87436a9442'
  'c3ca3d37eb57b0e1773a034325ba9afbd6dd79ee80345fbac6616aefa3845314'
)

_deb="whatRust_${pkgver}_amd64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' \) -exec chmod a+x {} +

  # .desktop, polkit policy, dan aset data tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.policy' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' \) -exec chmod 644 {} +

  # Entry point di /usr/bin wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # Pasang lisensi MIT upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
