Plist files driving two jobs: log rotation and a weekly disk usage report.
Install by copying to ~/Library/LaunchAgents, then launchctl load the plist.
Standard output and error are redirected to ~/Library/Logs so failures leave a trace.
Unload before editing and reload after, or launchd keeps the old copy.