# Maintainer: MicLeh <micleh at proton dot me>
pkgname=bibox-bin
pkgver=8.7.0
pkgrel=1
pkgdesc="Official client for Westermann textbooks"
arch=('x86_64')
url="https://www.bibox.schule"
license=('LicenseRef-Westermann')
# inetutils - prevent /bin/sh: line 1: hostname: command not found
depends=('org.freedesktop.secrets' 'libsecret' 'gtk3' 'ffmpeg' 'pango' 'inetutils')
# apps/linux-deb always redirects to the newest release; the versioned file
# behind it stays available, so pin that (reproducible checksum).
# New version: curl -sI https://static.bibox2.westermann.de/apps/linux-deb | grep -i location
source=("${pkgname}-${pkgver}.deb::https://static.bibox2.westermann.de/electron/autoUpdate/BiBox%20${pkgver}.deb")
options=('!debug') # prebuilt Electron app, nothing to debug
noextract=("${pkgname}-${pkgver}.deb")
b2sums=('2b52044b77c0a45cf39f2e3e9ef285dba8f24347a6aa44f321926b3264a61bddd66bea8eabb5dd9832c162d1ae64f5d6656fccff84ef069b18c2a6a959cd4df5')

prepare() {
    ar x "${pkgname}-${pkgver}.deb"
    tar -xf data.tar.xz
    
    # normalize upstream install path
    mv opt/BiBox opt/bibox
}

package() {
    mkdir -p "${pkgdir}/opt/bibox"
    cp -a "opt/bibox/." "${pkgdir}/opt/bibox/"

    install -d "${pkgdir}/usr/bin"
    cat > "${pkgdir}/usr/bin/bibox" << 'EOF'
#!/bin/sh

# Upstream checks APPIMAGE and logs a warning when unset.
export APPIMAGE="/opt/bibox/bibox"

exec /opt/bibox/bibox "$@"
EOF
    chmod 755 "${pkgdir}/usr/bin/bibox"

    install -Dm644 usr/share/applications/BiBox.desktop "${pkgdir}/usr/share/applications/bibox.desktop"
    sed -i 's|Icon=/usr/share/icons/hicolor/0x0/apps/bibox2.png|Icon=/usr/share/icons/hicolor/1024x1024/apps/bibox.png|g' "${pkgdir}/usr/share/applications/bibox.desktop"

    # Point desktop launcher to package-managed wrapper.
    sed -i 's|Exec=/opt/BiBox/bibox %U|Exec=/usr/bin/bibox %U|g' "${pkgdir}/usr/share/applications/bibox.desktop"

    install -Dm644 usr/share/icons/hicolor/1024x1024/apps/bibox.png "${pkgdir}/usr/share/icons/hicolor/1024x1024/apps/bibox.png"

    # Westermann ships no license text of its own; the bundled Electron and
    # Chromium licenses are the only ones in the .deb.
    install -Dm644 opt/bibox/LICENSE.electron.txt opt/bibox/LICENSES.chromium.html -t "${pkgdir}/usr/share/licenses/${pkgname}/"
}
