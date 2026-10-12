### Preference keys
File domain : `fr.jeremyb.sumb`
| Key | Type | Introduced | Default | Description |
|---|---|---|---|---|
| `hideIconWhenUpToDate` | boolean | 1.0.0 | `false` | Remove the SUMB icon from the menu bar when the Mac is up to date. |
| `showDockIcon` | boolean | 1.4.0 | `false` | Show the SUMB icon in the Dock when an update is available, with the countdown in a red badge. |
| `disableContextMenuActions` | boolean | 1.0.0 | `false` | Hide the Settings menu. Holding Option while right-clicking the menu bar icon still reveals it, as does relaunching SUMB.app. |
| `ignoreAppleUpdateChannel` | boolean | 1.0.3 | `false` | Ignore updates from the standard Apple software update channel; only take managed update declarations (DDM) into account. |
| `notificationsEnabled` | boolean | 1.0.0 | `true` | Allow SUMB to post reminder notifications about the scheduled macOS update. |
| `notificationSound` | string | 1.1.1 | *(empty)* | Sound played with the notification. Type only the filename with its extension, not the full path. Leave empty for the system default tone. Only files located in `/System/Library/Sounds` are supported (e.g., `Blow.aiff` `Sosumi.aiff` `Morse.aiff`). |
| `dotBlinkingDays` | integer | 1.3.0 | `0` | Number of days before the update deadline at which the red dot on the menu bar icon starts blinking. `0` turns blinking off. |
| `reminderThresholdDays` | integer | 1.0.0 | `2` | Days remaining before the update deadline at which SUMB starts sending reminder notifications. (min: 0) |
| `reminderIntervalMinutes` | integer | 1.0.0 | `120` | Time in minutes between two reminder notifications. (min: 1) |
| `reminderNotificationTitle` | string | 1.0.0 | `Managed Update` | Title displayed in the reminder notification. Supports `$VERSION`, `$DATE` and `$COUNTDOWN` variables. |
| `reminderNotificationBody` | string | 1.0.0 | `An update to macOS $VERSION has been scheduled for $DATE.` | Body text of the reminder notification. Supports `$VERSION`, `$DATE` and `$COUNTDOWN` variables. |
| `localizedPopoverTitle` | string | 1.0.0 | `macOS Update` | Title shown at the top of the popover displayed when the user clicks the menu bar icon. |
| `localizedRestartWarning` | string | 1.0.0 | `Be aware that your Mac will automatically restart after the deadline. [Learn more...](https://support.apple.com/en-us/100100)` | Warning at the bottom of the popover. Supports Markdown links. |
| `localizedUpdateNowButton` | string | 1.0.0 | `Open Software Update` | Label of the button that takes the user to Software Update. |
| `localizedUpToDateMessage` | string | 1.0.0 | `Your Mac is up to date.` | Message displayed in the popover when the Mac is up to date. |
| `localizedUpdatingMenuBar` | string | 1.0.0 | `Preparing update...` | Text shown in the menu bar while the update is being prepared. |
| `localizedDayPrefix` | string | 1.0.8 | *(empty)* | Text placed before the number of days remaining in the menu bar countdown. |
| `localizedDaySuffix` | string | 1.0.0 | `d` | Suffix appended to the number of days remaining (e.g. "j" in French, "t" in German). |


### Configuration Profile
File domain : `fr.jeremyb.sumb`

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>disableContextMenuActions</key>
	<false/>
	<key>dotBlinkingDays</key>
	<integer>0</integer>
	<key>hideIconWhenUpToDate</key>
	<false/>
	<key>ignoreAppleUpdateChannel</key>
	<false/>
	<key>localizedDayPrefix</key>
	<string></string>
	<key>localizedDaySuffix</key>
	<string>d</string>
	<key>localizedPopoverTitle</key>
	<string>macOS Update</string>
	<key>localizedRestartWarning</key>
	<string>Be aware that your Mac will automatically restart after the deadline. [Learn more...](https://support.apple.com/en-us/100100)</string>
	<key>localizedUpToDateMessage</key>
	<string>Your Mac is up to date.</string>
	<key>localizedUpdateNowButton</key>
	<string>Open Software Update</string>
	<key>localizedUpdatingMenuBar</key>
	<string>Preparing update...</string>
	<key>notificationSound</key>
	<string></string>
	<key>notificationsEnabled</key>
	<true/>
	<key>reminderIntervalMinutes</key>
	<integer>120</integer>
	<key>reminderNotificationBody</key>
	<string>An update to macOS $VERSION has been scheduled for $DATE.</string>
	<key>reminderNotificationTitle</key>
	<string>Managed Update</string>
	<key>reminderThresholdDays</key>
	<integer>2</integer>
	<key>showDockIcon</key>
	<false/>
</dict>
</plist>
```