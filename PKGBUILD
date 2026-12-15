# Maintainer: artback <artback@users.noreply.github.com>
#
# trnscrb is a prebuilt Linux bundle: the Swift CLI, the session daemon,
# and the GTK shell, plus the Swift runtime and ctranslate2 libraries the
# binaries link against. The bundle is produced by the trnscrb release
# workflow from deploy/Dockerfile.gui — the same image the standalone
# install path uses, so what the AUR ships is what was built and tested.

pkgname=trnscrb-bin
pkgver=0.9.21
pkgrel=1
pkgdesc="Transcription and dictation: Swift CLI, session daemon and GTK shell"
arch=(x86_64)
url="https://github.com/artback/trnscrb"
license=(MIT)
depends=(gtk4 pipewire)
optdepends=(
    "gtk4-layer-shell: HUD pill as a layer-shell surface on Wayland"
)
source=("url::https://github.com/artback/trnscrb/releases/download/v${pkgver}/trnscrb-linux-x86_64.tar.gz"
        "trnscrb-daemon.service"
        "trnscrb-shell.service")
sha256sums=("d1c9ee5f6b043f5baede352dcb4fc6ac2cd9f1dc095c675bd7fea78345c0bb20"
            "326d5790b6d96fd152734f4b9d4c8bc87d4ca0cb7ee62a515e0c07e0d69f73e1"
            "c446bcbd6a368f2124a438dcc570826fe0b5db629be163d4bd4cb3f7c2a7d7e4")

package() {
    # Binaries.
    install -Dm755 trnscrb-linux-x86_64/bin/trnscrb -t "$pkgdir/usr/bin"
    install -Dm755 trnscrb-linux-x86_64/bin/trnscrb-daemon -t "$pkgdir/usr/bin"
    install -Dm755 trnscrb-linux-x86_64/bin/trnscrb-shell -t "$pkgdir/usr/bin"

    # Swift runtime and ctranslate2 libs. The binaries carry a RUNPATH
    # pointing at the build image's layout; the ld.so cache entry below is
    # what resolves them on a normal system. Only the top-level .so files:
    # the .swiftmodule/x86_64 subdirectories are compiler artifacts.
    install -Dm644 trnscrb-linux-x86_64/swift/*.so* -t "$pkgdir/usr/lib/trnscrb/swift"
    install -Dm644 trnscrb-linux-x86_64/ct2/* -t "$pkgdir/usr/lib/trnscrb/ct2"
    mkdir -p "$pkgdir/etc/ld.so.conf.d"
    printf '/usr/lib/trnscrb/swift\n/usr/lib/trnscrb/ct2\n' \
        > "$pkgdir/etc/ld.so.conf.d/trnscrb.conf"

    # Spec fallback (the daemon also writes one into XDG_CONFIG_HOME at
    # startup when missing).
    install -Dm644 trnscrb-linux-x86_64/share/ui-spec.json \
        -t "$pkgdir/usr/local/share/trnscrb"

    install -Dm644 trnscrb-daemon.service -t "$pkgdir/usr/lib/systemd/user"
    install -Dm644 trnscrb-shell.service -t "$pkgdir/usr/lib/systemd/user"
}

post_install() {
    ldconfig
}

post_upgrade() {
    ldconfig
}