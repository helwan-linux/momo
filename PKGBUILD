# Maintainer: Saeed Badrelden <helwanlinux@gmail.com>
pkgname=momo
pkgver=1.2.0
pkgrel=1
pkgdesc="Momo - Helwan Linux Smart Diagnostics Tool (TUI, verdicts, reports, log comparison)"
arch=('any')   # pure Python script
url="https://github.com/helwan-linux/momo"
license=('GPL3')
depends=('python' 'coreutils' 'util-linux' 'procps-ng' 'iputils' 'lm_sensors' 'smartmontools'
         'hdparm' 'nvme-cli' 'stress-ng' 'memtester' 'sysbench' 'fio' 'iperf3' 'mtr')
optdepends=('sudo: needed for the NVMe test when not running as root'
            'systemd: failed-services check')
source=("${pkgname}::git+${url}.git")
sha256sums=('SKIP')

package() {
    install -Dm755 "${srcdir}/${pkgname}/momo" "${pkgdir}/usr/bin/momo"
}
