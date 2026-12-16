# Publishing AnyDusk

Build the application from the private project. Add only `AnyDuskSetup-{version}.exe` and its matching `.sha256` sidecar to `dist/` in this repository. Push those package files to the default branch; the release workflow verifies the version and checksum before publishing a GitHub Release.

Keep application source, project files, and build outputs other than the setup package out of this public repository. It must remain public so installed copies can read releases and download updates.
