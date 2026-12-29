# Changes in vscpl2drv-multicast

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## v2026.12.4 - 2026-12-29

- Tests: on Windows the UDP log test first reads the warning that syslog is ignored, as in vscpl2drv-udp
- Configuration: an invalid syslog-log-level is refused on Windows too (where syslog is ignored), as on Linux and macOS and as in vscpl2drv-udp
- vscp-multicast-peer: built on Windows again (a closing brace was missing in the Windows code that looks up the driver's exports)
- CI: vcpkg.json for the Windows build (expat, OpenSSL, pthreads); on macOS the multicast-loopback test is left out, as multicast does not loop back on GitHub's macOS runners
- Packages: Debian packages for amd64, arm64 and armhf, built in Debian bookworm (natively, the Raspberry Pi ones under emulation), whose Depends are the libraries the driver uses (found by dpkg-shlibdeps), not libexpat-dev and libssl-dev; they are also in the VSCP apt repository, https://apt.vscp.org. Also a tar.gz for macOS and a ZIP for Windows.
- CI: the build workflow (.github/workflows/build.yml) bumps the patch version on each push to main and builds and tests on Linux, the Raspberry Pi, macOS and Windows; a version tag makes the release, with the changes, all packages and their checksums (`.github/workflows/release.yml`; run by hand it is a dry run)
- Docs: link to the documentation at the top of the README
- vscp library b77097bc: VSCP event dates read from JSON and XML were one month late, and the legacy JSON key `vscpObId` is read
- Build the VSCP helper logging sources (vscphelperlogging.cpp and the forwarder), which vscphelper.cpp needs since the latest vscp
- Build against the latest vscp master (d75d4f5c6)
- Man pages: vscpl2drv-multicast(1) now lists every configuration setting and has an example; new vscp-multicast-peer(1). The man pages are built with pandoc in CMake; the old scripts are removed
- Fixed versioning (033a41c)
- Initial checkin of driver (b225661)
- Initial plan (bc23d68)
- Initial plan (98114c0)
- Initial commit (61db40c)

No release has been tagged yet.
