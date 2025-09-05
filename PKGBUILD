pkgname=dejavu-fonts-ttf
pkgver=2.37
pkgrel=1
pkgdesc="Font family based on the Bitstream Vera Fonts with a wider range of characters"
arch=('x86_64')
url="https://dejavu-fonts.github.io"
license=('Bitstream-Vera')
depends=('fontconfig')
source=(https://github.com/dejavu-fonts/dejavu-fonts/releases/download/version_${pkgver/./_}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(fa9ca4d13871dd122f61258a80d01751d603b4d3ee14095d65453b4e846e17d7)

package() {
    cd ${pkgname}-${pkgver}

    install -v -d -m755 ${pkgdir}/usr/share/fonts/dejavu
    install -v -m644 ttf/*.ttf ${pkgdir}/usr/share/fonts/dejavu

    install -dm755 ${pkgdir}/usr/share/fontconfig/conf.avail
    install -m644 fontconfig/*.conf ${pkgdir}/usr/share/fontconfig/conf.avail

    install -vdm755 ${pkgdir}/etc/fonts/conf.d
    ln -srt ${pkgdir}/etc/fonts/conf.d ${pkgdir}/usr/share/fontconfig/conf.avail/*
}