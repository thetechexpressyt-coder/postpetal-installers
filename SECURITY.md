# Security

**Only download Postpetal from https://postpetal.thetechexpress.in or this repository's Releases page.**
Any other site offering Postpetal is not ours.

## Check that your download is genuine
Every release has `SHA256SUMS.txt`, and the website shows the same fingerprint next to each download.
- Mac: `shasum -a 256 Postpetal-Mac.dmg`
- Windows (Command Prompt): `certutil -hashfile Postpetal-Windows-Setup.exe SHA256`

The result must match exactly. If it doesn't, delete the file and tell us.

## How the installers are made
- Built from Postpetal's private source code; the engine is compiled to native code (no source code inside).
- Windows installers are built by GitHub Actions with read-only access and build steps pinned to exact versions.
- Releases are immutable once published: a published file can't be swapped afterwards.
- Your accounts, posts and settings stay on your computer (Mac: `~/Library/Application Support/Postpetal`,
  Windows: `%APPDATA%\Postpetal`); paid features and platform permissions are checked on Postpetal's server.
- Signing: until the apps are signed with Apple and Microsoft certificates, your computer warns the first time
  you open them. That's expected for now; the fingerprint check above confirms the file is ours.

## Report a problem
Email **business@thetechexpress.in** with "Security" in the subject. Please don't post security issues publicly.
