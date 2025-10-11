pkgname=python-trove-classifiers
pkgver=2025.9.11.17
pkgrel=2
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
sha256sums=(1937c1004bdc176a140f0a6fa0a372e7dc1d93b1f5ba234cdf80d9371ac3818c)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir="$pkgdir" dist/*.whl
}
