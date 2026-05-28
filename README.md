# SleepWatcher 2.2.1-applesilicon.1

SleepWatcher is a command line daemon that monitors Mac sleep, wake, display, idle, resume, and power-source events and runs user-supplied shell commands.

This tree is based on SleepWatcher 2.2.1 by Bernhard Baehr. The original `ReadMe.rtf` is preserved, and the manual page has been refreshed for modern `mandoc`. This modernized build keeps the GPLv3-or-later license and adds native macOS 15+ build support for both Apple Silicon and Intel Macs.

The fork version is `2.2.1-applesilicon.1`: upstream `2.2.1` plus downstream Apple Silicon and current macOS compatibility fixes.

Notable changes in this tree:

- Builds a universal `arm64` + `x86_64` binary by default.
- Uses `kIOMainPortDefault` instead of deprecated IOKit master-port APIs.
- Fixes pidfile ownership lifetime during reconfiguration.
- Restores Apple Silicon display hooks by using `IOMobileFramebuffer` polling when framebuffer services are present, while keeping the legacy `IODisplayWrangler` path for older systems.

## Requirements

- macOS 15 or newer for the default build settings.
- Xcode Command Line Tools:

```sh
xcode-select --install
```

For public Developer ID signing and notarization, you also need:

- An Apple Developer Program membership.
- A `Developer ID Application` certificate in your login keychain.
- Xcode or Command Line Tools new enough to include `xcrun notarytool`.

## Build

Build from the `sources` directory:

```sh
cd sources
make clean
make
cd ..
```

The resulting binary is:

```sh
sources/sleepwatcher
```

Verify that it is universal:

```sh
lipo -archs sources/sleepwatcher
```

Expected output:

```text
x86_64 arm64
```

Basic tests:

```sh
sources/sleepwatcher -v
sources/sleepwatcher -g
arch -arm64 sources/sleepwatcher -v
arch -x86_64 sources/sleepwatcher -v
```

`sleepwatcher -v` prints the version and exits with status 2.

Optional static analyzer checks:

```sh
cd sources
xcrun clang --analyze -O3 -Wall -Wextra -Wno-unused-parameter \
  -mmacosx-version-min=15.0 -arch arm64 \
  sleepwatcher.c

xcrun clang --analyze -O3 -Wall -Wextra -Wno-unused-parameter \
  -mmacosx-version-min=15.0 -arch x86_64 \
  sleepwatcher.c
cd ..
```

## Local Ad-Hoc Signing

For local command line use, an ad-hoc signature is usually enough:

```sh
codesign --force --sign - sources/sleepwatcher
codesign --verify --strict --verbose=4 sources/sleepwatcher
```

Ad-hoc signing does not identify a developer and does not replace Developer ID notarization for public downloads. If a downloaded archive is quarantined, Gatekeeper may still warn that macOS cannot verify the binary.

## Developer ID Signing

For public distribution, sign the binary with a Developer ID Application certificate and the hardened runtime:

```sh
IDENTITY='Developer ID Application: Your Name (TEAMID)'

codesign --force \
  --options runtime \
  --timestamp \
  --sign "$IDENTITY" \
  sources/sleepwatcher

codesign --verify --strict --verbose=4 sources/sleepwatcher
```

Use `security find-identity` to list available signing identities:

```sh
security find-identity -v -p codesigning
```

## Notarize a Release DMG

Run the Developer ID signing step above before creating the release DMG.

Store notarization credentials once:

```sh
xcrun notarytool store-credentials sleepwatcher-notary \
  --apple-id "$APPLE_ID" \
  --team-id "$TEAM_ID" \
  --password "$APP_SPECIFIC_PASSWORD"
```

Create a distributable disk image:

```sh
VERSION=2.2.1-applesilicon.1
DIST="dist/SleepWatcher-$VERSION"

rm -rf dist
mkdir -p "$DIST"
cp sources/sleepwatcher "$DIST/"
cp sleepwatcher.8 ReadMe.rtf "$DIST/"
cp -R config "$DIST/"

hdiutil create \
  -volname "SleepWatcher $VERSION" \
  -srcfolder "$DIST" \
  -ov \
  -format UDZO \
  "dist/SleepWatcher-$VERSION.dmg"
```

Submit, staple, and validate:

```sh
xcrun notarytool submit "dist/SleepWatcher-$VERSION.dmg" \
  --keychain-profile sleepwatcher-notary \
  --wait

xcrun stapler staple "dist/SleepWatcher-$VERSION.dmg"
xcrun stapler validate "dist/SleepWatcher-$VERSION.dmg"
spctl --assess --type open --verbose "dist/SleepWatcher-$VERSION.dmg"
spctl --assess --type execute --verbose sources/sleepwatcher
```

## Manual Installation

Install the binary and man page:

```sh
sudo mkdir -p /usr/local/sbin /usr/local/share/man/man8
sudo install -m 755 sources/sleepwatcher /usr/local/sbin/sleepwatcher
sudo install -m 644 sleepwatcher.8 /usr/local/share/man/man8/sleepwatcher.8
```

Confirm the installed binary:

```sh
/usr/local/sbin/sleepwatcher -v
man sleepwatcher
```

## Run in the Foreground

Before installing a launchd job, test your command line in Terminal:

```sh
/usr/local/sbin/sleepwatcher \
  --verbose \
  --sleep "$HOME/.sleep" \
  --wakeup "$HOME/.wakeup"
```

Display-hook test:

```sh
/usr/local/sbin/sleepwatcher \
  --verbose \
  --displaydim '/usr/bin/true' \
  --displayundim '/usr/bin/true' \
  --displaysleep '/usr/bin/true' \
  --displaywakeup '/usr/bin/true'
```

On Apple Silicon Macs, the display hooks use framebuffer polling. In verbose mode, startup should include:

```text
sleepwatcher: using IOMobileFramebuffer display polling
```

When the display dims, turns off, wakes, or undims without sleeping, SleepWatcher should log the corresponding command.

## Install as a User LaunchAgent

This is the recommended mode for a single-user Mac and for features that depend on the GUI session, including idle and resume monitoring.

Create your scripts:

```sh
cat > "$HOME/.sleep" <<'SH'
#!/bin/sh
# Put sleep actions here.
SH

cat > "$HOME/.wakeup" <<'SH'
#!/bin/sh
# Put wake actions here.
SH

chmod +x "$HOME/.sleep" "$HOME/.wakeup"
```

Install the example LaunchAgent:

```sh
mkdir -p "$HOME/Library/LaunchAgents"
cp config/de.bernhard-baehr.sleepwatcher-20compatibility-localuser.plist \
  "$HOME/Library/LaunchAgents/de.bernhard-baehr.sleepwatcher.plist"
```

Load or restart it:

```sh
launchctl bootout "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/de.bernhard-baehr.sleepwatcher.plist" 2>/dev/null || true

launchctl bootstrap "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/de.bernhard-baehr.sleepwatcher.plist"

launchctl kickstart -k "gui/$(id -u)/de.bernhard-baehr.sleepwatcher"
```

Check status:

```sh
launchctl print "gui/$(id -u)/de.bernhard-baehr.sleepwatcher"
```

Stop it:

```sh
launchctl bootout "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/de.bernhard-baehr.sleepwatcher.plist"
```

## Example: One Script for Wake, Display Wake, Login, and Reboot

This user LaunchAgent setup runs one event script for `sleep-wake`, `display-wake`, `display-undim`, `login`, `reboot`, and `launchd-start`.

Create the event script:

```sh
mkdir -p "$HOME/bin" "$HOME/Library/Logs"

cat > "$HOME/bin/sleepwatcher-event" <<'SH'
#!/bin/sh
event="$1"
log="$HOME/Library/Logs/sleepwatcher-events.log"

printf '%s\t%s\n' "$(date '+%Y-%m-%d %H:%M:%S %z')" "$event" >> "$log"

case "$event" in
  sleep-wake) ;;
  display-wake) ;;
  display-undim) ;;
  login) ;;
  reboot) ;;
  launchd-start) ;;
esac
SH

chmod +x "$HOME/bin/sleepwatcher-event"
```

Create the wrapper that launchd starts:

```sh
cat > "$HOME/bin/sleepwatcher-user-agent" <<'SH'
#!/bin/sh
event="$HOME/bin/sleepwatcher-event"
boot_file="$HOME/.sleepwatcher-last-boot"
boot_time="$(sysctl -n kern.boottime | awk -F'[ ,}]+' '{print $5}')"
last_boot="$(cat "$boot_file" 2>/dev/null)"

"$event" launchd-start

if [ "$boot_time" != "$last_boot" ]; then
  printf '%s\n' "$boot_time" > "$boot_file"
  "$event" reboot
fi
"$event" login

exec /usr/local/sbin/sleepwatcher \
  --verbose \
  --wakeup "$event sleep-wake" \
  --displaywakeup "$event display-wake" \
  --displayundim "$event display-undim"
SH

chmod +x "$HOME/bin/sleepwatcher-user-agent"
```

Create and load the LaunchAgent:

```sh
mkdir -p "$HOME/Library/LaunchAgents"

cat > "$HOME/Library/LaunchAgents/local.sleepwatcher.user-agent.plist" <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>local.sleepwatcher.user-agent</string>
  <key>ProgramArguments</key>
  <array>
    <string>$HOME/bin/sleepwatcher-user-agent</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
</dict>
</plist>
PLIST

launchctl bootout "gui/$(id -u)" "$HOME/Library/LaunchAgents/local.sleepwatcher.user-agent.plist" 2>/dev/null || true
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/local.sleepwatcher.user-agent.plist"
launchctl kickstart -k "gui/$(id -u)/local.sleepwatcher.user-agent"
```

## Install as a System LaunchDaemon

Use this only when you need a system-wide daemon. A LaunchDaemon runs as root and does not have the same GUI session context as a user LaunchAgent.

Install the example daemon plist and compatibility scripts:

```sh
sudo cp config/de.bernhard-baehr.sleepwatcher-20compatibility.plist \
  /Library/LaunchDaemons/de.bernhard-baehr.sleepwatcher.plist

sudo cp config/rc.sleep config/rc.wakeup /etc/
sudo chmod 644 /Library/LaunchDaemons/de.bernhard-baehr.sleepwatcher.plist
sudo chmod 755 /etc/rc.sleep /etc/rc.wakeup
```

Load or restart it:

```sh
sudo launchctl bootout system \
  /Library/LaunchDaemons/de.bernhard-baehr.sleepwatcher.plist 2>/dev/null || true

sudo launchctl bootstrap system \
  /Library/LaunchDaemons/de.bernhard-baehr.sleepwatcher.plist

sudo launchctl kickstart -k system/de.bernhard-baehr.sleepwatcher
```

Check status:

```sh
sudo launchctl print system/de.bernhard-baehr.sleepwatcher
```

Stop it:

```sh
sudo launchctl bootout system \
  /Library/LaunchDaemons/de.bernhard-baehr.sleepwatcher.plist
```

## Upgrade an Existing Install

Replace the binary and man page:

```sh
sudo install -m 755 sources/sleepwatcher /usr/local/sbin/sleepwatcher
sudo install -m 644 sleepwatcher.8 /usr/local/share/man/man8/sleepwatcher.8
```

Then restart the loaded job:

```sh
launchctl kickstart -k "gui/$(id -u)/de.bernhard-baehr.sleepwatcher"
```

Or, for a system daemon:

```sh
sudo launchctl kickstart -k system/de.bernhard-baehr.sleepwatcher
```

## License

SleepWatcher is distributed under the GNU General Public License, version 3 or later. See `LICENSE` for the full license text.

## References

- Original SleepWatcher homepage: <https://www.bernhard-baehr.de/>
- Apple notarization overview: <https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution>
- Apple custom notarization workflow: <https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow>
- GNU General Public License: <https://www.gnu.org/licenses/gpl-3.0.html>
