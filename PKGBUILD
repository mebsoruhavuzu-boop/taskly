# Maintainer: Ismail Aslan <noticelinux@gmail.com>
pkgname=taskly-bin
pkgver=1.0.43
pkgrel=2
pkgdesc="Offline-first tasks, notes & visual tables synced across Linux, Android & Web"
arch=('x86_64')
url="https://github.com/mebsoruhavuzu-boop/taskly"
license=('LicenseRef-Proprietary')
depends=('gtk3' 'glib2' 'libepoxy' 'libayatana-appindicator' 'libdbusmenu-glib' 'libsecret' 'gstreamer' 'gst-plugins-base-libs' 'gst-plugins-good' 'libglvnd')
provides=('taskly')
conflicts=('taskly')
# Önceden derlenmiş Flutter ELF içeriğini yeniden strip/debug işlemine sokma.
options=('!strip' '!debug')

source=(
  "taskly-${pkgver}-x86_64.tar.gz::https://taskly-notes.web.app/downloads/taskly-${pkgver}-x86_64.tar.gz"
  "taskly.desktop"
  "taskly.png"
  "LICENSE"
)

sha256sums=(
  'e029da408413b3b216421e33ded9164a85bce43eeb85c6f1e8e90fc7ef3fa6cd'
  '14bd92127ee5192cfef6a4d5afd3d3d96a0b1d840c565f3460e2860f8b820372'
  'a83767f8fdabc7a4fe028d6076473762ef88fd61f7c9064803b3b530137b94cf'
  '9754bfdb283f958b8041fa66b06626b5abcc46fd119cc539e6e19ae6333e2d9e'
)

package() {
  # Uygulama ikili dosyalarını ve kaynaklarını /opt/taskly altına yükle
  install -d "${pkgdir}/opt/taskly"
  cp -r "${srcdir}/data" "${pkgdir}/opt/taskly/"
  cp -r "${srcdir}/lib" "${pkgdir}/opt/taskly/"
  install -Dm755 "${srcdir}/taskly" "${pkgdir}/opt/taskly/taskly"

  # Sistem geneli çalıştırılabilir symlink oluştur
  install -d "${pkgdir}/usr/bin"
  ln -sf /opt/taskly/taskly "${pkgdir}/usr/bin/taskly"

  # Masaüstü entegrasyonu (.desktop dosyası)
  install -Dm644 "${srcdir}/taskly.desktop" "${pkgdir}/usr/share/applications/taskly.desktop"

  # Uygulama ikonu
  install -Dm644 "${srcdir}/taskly.png" "${pkgdir}/usr/share/icons/hicolor/256x256/apps/taskly.png"

  # Lisans dosyası
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
