# CSY Code server builds

The Linux builds of `csy-code serve`, one file per version and architecture. The CSY Code app downloads the one it needs the first time you set up a machine over SSH.

You don't need to download anything here by hand. If you do, check the file before running it: every CSY Code version carries the size and SHA-256 of its builds, and the app refuses a file that doesn't match.

Each release is named after the app version it belongs to (`v0.3.0-beta.2`, ...). The file is `csy-code-<version>-linux-x64`, a single binary that needs no Node.

Linux arm64 is paused from 0.3.0-beta.2 until it has run on a real arm64 machine. `v0.3.0-beta.1` still has an arm64 file, and machines set up with it keep working.
