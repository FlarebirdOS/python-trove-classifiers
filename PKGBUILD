pkgname=python-trove-classifiers
pkgver=2025.8.26.11
pkgrel=1
pkgdesc="Canonical source for classifiers on PyPI (pypi.org)"
arch=('x86_64')
url="https://github.com/pypa/trove-classifiers"
license=('Apache-2.0')
depends=('python')
makedepends=(
    'python-build'
    'python-calver'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/pypa/trove-classifiers/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(5419f84b8d193fa12ea62ab9950ca1a9459a2a3c0e879609cb020c1ccde3eabf)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir="$pkgdir" dist/*.whl
}
