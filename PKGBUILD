pkgname=(
    python-pyside6
    pyside6-tools
    python-shiboken6
)
pkgbase=pyside6
pkgver=6.10.0
pkgrel=1
arch=('x86_64')
url="https://www.qt.io"
license=(
    'GPL-3.0-only'
    'LGPL-3.0-only'
    'LicenseRef-Qt-Commercial'
    'Qt-GPL-exception-1.0'
)
makedepends=(
    'clang'
    'cmake'
    'git'
    'llvm'
    'ninja'
    'python-numpy'
    'python-setuptools'
    'qt6-qt3d'
    'qt6-qtcharts'
    'qt6-qtconnectivity'
    'qt6-qtdatavis3d'
    'qt6-qtgraphs'
    'qt6-qthttpserver'
    'qt6-qtlocation'
    'qt6-qtmultimedia'
    'qt6-qtnetworkauth'
    'qt6-qtpositioning'
    'qt6-qtquick3d'
    'qt6-qtremoteobjects'
    'qt6-qtscxml'
    'qt6-qtsensors'
    'qt6-qtserialbus'
    'qt6-qtserialport'
    'qt6-qtshadertools'
    'qt6-qtspeech'
    'qt6-qtsvg'
    'qt6-qttools'
    'qt6-qtwebchannel'
    'qt6-qtwebengine'
    'qt6-qtwebsockets'
)
source=(git+https://code.qt.io/pyside/pyside-setup#tag=v${pkgver}
    fix-header-install-dir.patch )
sha256sums=(e662a37c7f3f416d896501df07ad99103df5758a07c19f0c5493f96c199046d7
    3bc87409ea3dc41847f1d5d7612fd97931b67f1b40510b465543a8ef5c9764ff)

prepare() {
    cd pyside-setup

    # Revert broken cmake files
    git revert -n 05e328476f2d6ef8a0f3f44aca1e5b1cdb7499fc

    # Revert broken header install dir
    patch -p1 -i ${srcdir}/fix-header-install-dir.patch
}

build() {
    cd pyside-setup

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LIB_SUFFIX=64
        -D SHIBOKEN_PYTHON_LIBRARIES=`pkgconf python3-embed --libs`
        -D BUILD_TESTS=OFF
        -D FORCE_LIMITED_API=no
        -D NO_QT_TOOLS=yes
    )

    cmake "${cmake_args[@]}"

    PYTHONPATH=${PWD}/flarebird-build/sources cmake --build flarebird-build
}

package_python-pyside6() {
    pkgdesc='Enables the use of Qt6 APIs in Python applications'
    depends=(
        'gcc-libs'
        'glibc'
        'python'
        'python-shiboken6'
        'qt6-qtbase'
        'qt6-qtdeclarative'
    )

    cd pyside-setup

    DESTDIR=${pkgdir} cmake --install flarebird-build/sources/pyside6

    # Install egg-info
    export PATH="/usr/lib64/qt6/bin:${PATH}"

    python3 setup.py egg_info --build-type=pyside6

    _pythonpath=`python3 -c "from sysconfig import get_path; print(get_path('platlib'))"`
    cp -r PySide6.egg-info ${pkgdir}/${_pythonpath}
}

package_pyside6-tools() {
    pkgdesc='Tools for pyside6'
    depends=(
        'python'
        'python-pyside6'
    )

    cd pyside-setup

    DESTDIR=${pkgdir} cmake --install flarebird-build/sources/pyside-tools

    # Add convenience pyside6-designer wrapper
    # Entry points in /usr/bin are not installed in the cmake build. This is the only one that does anything besides wrapping the Qt executable
    echo "export LD_PRELOAD="`python3 -c "from sysconfig import get_config_var; print(get_config_var('LDLIBRARY'))"` > pyside6-designer
    echo "exec designer6 \$@" >> pyside6-designer
    install -Dm755 pyside6-designer -t ${pkgdir}/usr/bin
}

package_python-shiboken6() {
    pkgdesc="Generates bindings for C++ libraries using CPython source code"
    depends=(
        'clang'
        'gcc-libs'
        'glibc'
        'libxml2'
        'libxslt'
        'llvm'
        'python'
        'qt6-qtbase'
    )

    cd pyside-setup

    DESTDIR=${pkgdir} cmake --install flarebird-build/sources/shiboken6

    # Install egg-info
    export PATH="/usr/lib64/qt6/bin:${PATH}"

    python3 setup.py egg_info --build-type=shiboken6
    python3 setup.py egg_info --build-type=shiboken6-generator

    _pythonpath=`python3 -c "from sysconfig import get_path; print(get_path('platlib'))"`
    cp -r shiboken6*.egg-info ${pkgdir}/${_pythonpath}
}
