Modified rcork plist for Mac to dynamically update to send push notifications


<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.rcork.plexwatch</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/perl</string>
        <string>/Users/path/plexconnect/plexWatch-master/plexWatch.pl</string>
        <string>--notify</string>
        <string>--recently_added=movie,show</string>
    </array>
    <key>WatchPaths</key>
    <array>
        <string>/Users/path/Library/Application Support/Plex Media Server/Plug-in Support/Databases</string>
    </array>
    <key>ThrottleInterval</key>
    <integer>300</integer>
</dict>
</plist>

