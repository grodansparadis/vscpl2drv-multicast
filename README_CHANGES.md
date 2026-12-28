# Changes in vscpl2drv-multicast

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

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
