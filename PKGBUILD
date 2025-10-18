pkgname=libsasl 
pkgver=2.1.28
pkgrel=1
pkgdesc="Cyrus Simple Authentication Service Layer (SASL) library"
arch=('x86_64')
url="https://www.cyrusimap.org/sasl"
license=('BSD-3-Clause-Attribution')
depends=(
    'gdbm'
    'glibc'
    'openssl'
)
makedepends=(
    'git'
    'krb5'
    'libldap'
    'mariadb-libs'
    'postgresql-libs'
    'sqlite'
)
source=(git+ssh://git@github.com/cyrusimap/cyrus-sasl.git#tag=cyrus-sasl-${pkgver})
sha256sums=(c9c70b96552ce226be66373e5a96235c138862b02a200848e8e0b203cf2ce232)

prepare() {
    cd cyrus-sasl

    local commit
    local cherry_picks=(
        2d2e97b0eb53fa7f87a3bf1529d8f712dd954480  # fix for CVE-2022-24407
        266f0acf7f5e029afbb3e263437039e50cd6c262  # fix issues with time.h detection https://github.com/cyrusimap/cyrus-sasl/issues/859
        887dbc0435056ec58ee48c4d803f110ade1e4c39  # openssl 3.0 support: https://github.com/cyrusimap/cyrus-sasl/pull/653
        dfaa62392e7caecc6ecf0097b4d73738ec4fc0a8  # openssl 3.0 support: https://github.com/cyrusimap/cyrus-sasl/pull/653
        c2bd3afbca57f176d8c650670ce371444bb7fcc0  # openssl 3.0 support: https://github.com/cyrusimap/cyrus-sasl/pull/653
        6c5e359681cf341d190bb7677b6cd2ece570ba2c  # gcc 15 support: https://github.com/cyrusimap/cyrus-sasl/pull/869
        79bce416883cab6dc45151575f2a66dc181c67e4  # gcc 15 support: https://github.com/cyrusimap/cyrus-sasl/pull/873
        c3ccead6ee3773f624708ca22be41292cd5ce557  # gcc 15 support: https://github.com/cyrusimap/cyrus-sasl/pull/873
    )

    for commit in "${cherry_picks[@]}"; do
        git cherry-pick -n ${commit}
    done

    autoreconf -fiv
}

build() {
    cd cyrus-sasl

    local configure_args=(
        --sysconfdir=/etc
        --infodir=/usr/share/info
        --mandir=/usr/share/man
        --disable-krb4
        --disable-macos-framework
        --disable-otp
        --disable-passdss
        --disable-srp
        --disable-srp-setpass
        --disable-static
        --enable-alwaystrue
        --enable-anon
        --enable-auth-sasldb
        --enable-checkapop
        --enable-cram
        --enable-digest
        --enable-gssapi
        --enable-ldapdb
        --enable-login
        --enable-ntlm
        --enable-plain
        --enable-shared
        --enable-sql
        --with-dblib=gdbm
        --with-devrandom=/dev/urandom
        --with-configdir=/etc/sasl2:/etc/sasl:/usr/lib64/sasl2
        --with-ldap
        --with-mysql=/usr
        --with-pam
        --with-pgsql=/usr/lib64
        --with-saslauthd=/var/run/saslauthd
        --with-sqlite3=/usr/lib64
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd cyrus-sasl

    make DESTDIR=${pkgdir} install-pkgconfigDATA

    local _target
    for _target in include lib sasldb plugins utils; do
        make -C ${_target} DESTDIR=${pkgdir} install
    done

    # remove files provided by extra/cyrus-sasl
    rm -fv ${pkgdir}/usr/lib64/sasl2/lib{gs2,gssapiv2,ldapdb,sql}.so*
}
