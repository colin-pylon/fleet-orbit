pkgname=fleet-orbit
pkgver=1.64.0
pkgrel=1
pkgdesc='Eases the deployment of osquery connected with a Fleet server.'
arch=(x86_64)
url='https://github.com/fleetdm/fleet/tree/main/orbit'
license=(MIT)
depends=(osquery)
optdepends=(
  'fleet-desktop: integration with Fleet Desktop applet'
)
makedepends=(go)
backup=(etc/default/fleet-orbit)
optdepends=()
source=(
  "https://github.com/fleetdm/fleet/archive/refs/tags/orbit-v$pkgver.tar.gz"
  'fleet-orbit-cleanup.hook'
  'fleet-orbit-config'
  'fleet-orbit.service'
)
sha512sums=('637f711c6803443e1f226032ebae12d2aa5b0f2f262e454dd727dcb135866c42f9c26ec398bbb0c0b3adc14571c30c99f1c4f42eac34dcf4267e1126464cf77b'
            'c4d4fdf980a891f5e56ca82173c57b60d0e157ef4af769fc5d9ecd7b9c70124402d694f35d48101e6633d0134ade9ab33cff3c129e2f603a6b7df1ee560eab5a'
            'deb799e212350ef17a4c5892bb6df5549e96b14d17fc06d5720f5aef1417b76629c24b9c93dc6b224bf44206a146b6feb34033c00f3d75e468c78ac5887bddad'
            '2641771325c80eb501739e2554b924974e030bfc91a708888786ab32fc37c9debee694dbf99755f18f135641fe72a0f4506c424f8b5ba7abd9369860e9157dc8')
install=fleet-orbit.install

build() {
  cd "${pkgname}-v${pkgver}"

  mkdir -p build
  go mod download

  isodate="$(TZ=UTC date +'%Y-%m-%dT%H:%M:%SZ')"
  importpath='github.com/fleetdm/fleet/v4/orbit/pkg/build'
  commitsha='5e2f9163460ac8246bbace9192bcb99e8a2989e3'

  ldflags="-s -w"
  ldflags="${ldflags} -X ${importpath}.Version=v${pkgver}"
  ldflags="${ldflags} -X ${importpath}.Commit=${commitsha}"
  ldflags="${ldflags} -X ${importpath}.Date=${isodate}"

  CGO_ENABLED=1 go build \
    -o build/ \
    -trimpath \
    -buildvcs=false \
    -ldflags="${ldflags}" \
    ./orbit/cmd/orbit/
}

package() {
  install -Dm644 'fleet-orbit-config' "${pkgdir}/etc/default/fleet-orbit"
  install -Dm644 'fleet-orbit.service' "${pkgdir}/usr/lib/systemd/system/fleet-orbit.service"
  install -Dm644 'fleet-orbit-cleanup.hook' "${pkgdir}/usr/share/libalpm/hooks/fleet-orbit-cleanup.hook"

  install -Dm644 "${pkgname}-v${pkgver}/orbit/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  install -Dm755 "${pkgname}-v${pkgver}/build/orbit" "${pkgdir}/opt/fleet-orbit/bin/orbit/linux/stable/orbit"
  ln -s "./linux/stable/orbit" "${pkgdir}/opt/fleet-orbit/bin/orbit/orbit"

  mkdir -p "${pkgdir}/opt/fleet-orbit/bin/osqueryd/linux/stable/"
  ln -s /usr/bin/osqueryd "${pkgdir}/opt/fleet-orbit/bin/osqueryd/linux/stable/osqueryd"
}
