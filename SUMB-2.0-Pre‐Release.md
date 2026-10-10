### Preference keys
File domain: `fr.jeremyb.sumb`
| Key | Type | Introduced in | Default | Description |
|---|---|---|---|---|
| `hideIconWhenUpToDate` | boolean | v1.0.0 | `false` | Remove the SUMB icon from the menu bar when the Mac is up to date. |
| `hideSettings` | boolean | v2.0.0 | `false` | Hide the Settings menu. Holding Option while right-clicking the menu bar icon still reveals it, as does relaunching SUMB.app. |
| `ignoreAppleUpdateChannel` | boolean | v1.0.3 | `false` | Ignore updates from the standard Apple software update channel; only take managed update declarations (DDM) into account. |
| `menubarDotBlinkingThresholdDays` | integer | v2.0.0 | `2` | Number of days before the update deadline at which the red dot on the menu bar icon starts blinking. `0` turns blinking off. |
| `menubarPrefix` | string | v2.0.0 | *(empty)* | Text placed before the number of days remaining in the menu bar countdown. |
| `menubarPreparingMessage` | string | v2.0.0 | `Preparing update...` | Text shown in the menu bar while the update is being prepared. |
| `menubarSuffix` | string | v2.0.0 | `d` | Text placed after the number of days remaining (e.g. "j" in French, "t" in German). |
| `notificationBody` | string | v2.0.0 | `An update to macOS $VERSION has been scheduled for $DATE.` | Body text of the reminder notification. Supports `$VERSION`, `$DATE` and `$COUNTDOWN` variables. |
| `notificationIntervalMinutes` | integer | v2.0.0 | `120` | Time in minutes between two reminder notifications. (min: 1) |
| `notificationSound` | string | v1.1.1 | *(empty)* | Alert sound, played with the notification and the Scheduler popup. Type only the filename with its extension, not the full path. Leave empty for the system default tone. Only files located in `/System/Library/Sounds` are supported (e.g., `Blow.aiff` `Sosumi.aiff` `Morse.aiff`). |
| `notificationThresholdDays` | integer | v2.0.0 | `4` | Days remaining before the update deadline at which SUMB starts sending reminder notifications. (min: 0) |
| `notificationTitle` | string | v2.0.0 | `Managed Update` | Title displayed in the reminder notification. Supports `$VERSION`, `$DATE` and `$COUNTDOWN` variables. |
| `notificationsEnabled` | boolean | v1.0.0 | `false` | Allow SUMB to post reminder notifications about the scheduled macOS update. |
| `popoverFooter` | string | v2.0.0 | `Be aware that your Mac will automatically restart after the deadline. [Learn more...](https://support.apple.com/en-us/100100)` | Warning at the bottom of the popover. Supports Markdown links. |
| `popoverTitle` | string | v2.0.0 | `macOS Update` | Title shown at the top of the popover. |
| `popoverUpToDateMessage` | string | v2.0.0 | `Your Mac is up to date.` | Message displayed in the popover when the Mac is up to date. |
| `popoverUpdateButton` | string | v2.0.0 | `Open Software Update` | Label of the button that takes the user to Software Update. |
| `popupBody` | string | v2.0.0 | `An update to macOS $VERSION has been scheduled for $DATE.` | Message of the Scheduler popup. Supports `$VERSION`, `$DATE` and `$COUNTDOWN` variables. |
| `popupCal1MondayHours` | string | v2.0.0 | `12,17` | Hours suggested on Monday, comma-separated from 0 to 23. `12,17` suggests 12h00 and 17h00. |
| `popupCal2TuesdayHours` | string | v2.0.0 | `12,17` | Hours suggested on Tuesday, comma-separated from 0 to 23. `12,17` suggests 12h00 and 17h00. |
| `popupCal3WednesdayHours` | string | v2.0.0 | `12,17` | Hours suggested on Wednesday, comma-separated from 0 to 23. `12,17` suggests 12h00 and 17h00. |
| `popupCal4ThursdayHours` | string | v2.0.0 | `12,17` | Hours suggested on Thursday, comma-separated from 0 to 23. `12,17` suggests 12h00 and 17h00. |
| `popupCal5FridayHours` | string | v2.0.0 | `12,17` | Hours suggested on Friday, comma-separated from 0 to 23. `12,17` suggests 12h00 and 17h00. |
| `popupCal6SaturdayHours` | string | v2.0.0 | *(empty)* | Hours suggested on Saturday, comma-separated from 0 to 23. |
| `popupCal7SundayHours` | string | v2.0.0 | *(empty)* | Hours suggested on Sunday, comma-separated from 0 to 23. |
| `popupEnabled` | boolean | v2.0.0 | `false` | Show the popup reminder at the start of each allowed hour. |
| `popupRescheduleButton` | string | v2.0.0 | `Remind Me` | Label of button that opens the Scheduler window. |
| `popupSchedulerHelp` | string | v2.0.0 | `Please select the times you are available to update your Mac.`<br>`You will get one popup reminder per selected hour.` | Instructions shown above the grid in the Scheduler window. |
| `popupThresholdDays` | integer | v2.0.0 | `2` | Days remaining before the update deadline at which the Scheduler popup starts showing. |
| `popupTitle` | string | v2.0.0 | `macOS Update` | Title of the popup reminder. |
| `popupUpdateButton` | string.0 | v2.0 | `Update Now` | Label of the popup update button, opens Software Update. |
| `showDockIcon` | boolean | v1.4.0 | `false` | Show the SUMB icon in the Dock when an update is available. |

### Application & Custom Settings
File domain : `fr.jeremyb.sumb`

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>hideIconWhenUpToDate</key>
	<false/>
	<key>hideSettings</key>
	<false/>
	<key>ignoreAppleUpdateChannel</key>
	<false/>
	<key>menubarDotBlinkingThresholdDays</key>
	<integer>2</integer>
	<key>menubarPrefix</key>
	<string></string>
	<key>menubarPreparingMessage</key>
	<string>Preparing update...</string>
	<key>menubarSuffix</key>
	<string>d</string>
	<key>notificationBody</key>
	<string>An update to macOS $VERSION has been scheduled for $DATE.</string>
	<key>notificationIntervalMinutes</key>
	<integer>120</integer>
	<key>notificationSound</key>
	<string></string>
	<key>notificationThresholdDays</key>
	<integer>4</integer>
	<key>notificationTitle</key>
	<string>Managed Update</string>
	<key>notificationsEnabled</key>
	<false/>
	<key>popoverFooter</key>
	<string>Be aware that your Mac will automatically restart after the deadline. [Learn more...](https://support.apple.com/en-us/100100)</string>
	<key>popoverTitle</key>
	<string>macOS Update</string>
	<key>popoverUpToDateMessage</key>
	<string>Your Mac is up to date.</string>
	<key>popoverUpdateButton</key>
	<string>Open Software Update</string>
	<key>popupBody</key>
	<string>An update to macOS $VERSION has been scheduled for $DATE.</string>
	<key>popupCal1MondayHours</key>
	<string>12,17</string>
	<key>popupCal2TuesdayHours</key>
	<string>12,17</string>
	<key>popupCal3WednesdayHours</key>
	<string>12,17</string>
	<key>popupCal4ThursdayHours</key>
	<string>12,17</string>
	<key>popupCal5FridayHours</key>
	<string>12,17</string>
	<key>popupCal6SaturdayHours</key>
	<string></string>
	<key>popupCal7SundayHours</key>
	<string></string>
	<key>popupEnabled</key>
	<false/>
	<key>popupRescheduleButton</key>
	<string>Remind Me</string>
	<key>popupSchedulerHelp</key>
	<string>Please select the times you are available to update your Mac.
You will get one popup reminder per selected hour.</string>
	<key>popupThresholdDays</key>
	<integer>2</integer>
	<key>popupTitle</key>
	<string>macOS Update</string>
	<key>popupUpdateButton</key>
	<string>Update Now</string>
	<key>showDockIcon</key>
	<false/>
</dict>
</plist>

```

### Popup Scheduler
SUMB can ask users to update their macOS during hours they choose. The weekly grid runs Monday to Sunday with one box per hour. Drag over boxes to select them: green for suggested hours in Settings, blue in the user's Scheduler window.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2c509fdb-6c60-4313-b28f-b44b1d7e0a36" />

**Suggested schedule:**
Set it with a profile, which locks the grid, using the keys `popupCal1MondayHours` to `popupCal7SundayHours`. Each key lists hours separated by commas: `9,10,11,14,15` suggests 09h00>11h59h and 14h00>15h59. An empty string suggests nothing that day.

**User schedule:**
Users open the Scheduler window in two ways: inside the popup when it appears, or the calendar button in the menu bar popover.
Their schedule replaces the suggested one. Closing the window with nothing selected restores the suggested schedule. Customize the text above the grid with `popupSchedulerHelp`.

**Popups:** They appear only when a managed update has a DDM deadline not yet passed. They show at the start of each allowed hour, centered on every screen, and in front of all windows.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d7db7b60-e1d1-42fb-8c20-c02405b40952" />

**Notes:** Popups currently don't honor Focus Mode. However, they wait during virtual meetings (mic or camera in use), and full screen QuickTime, VLC, IINA, Keynote, PowerPoint or Canva presentations. Edge case : Google Slides outside of a virtual meeting is not supported.


### Script
Revert user's reminder schedule to the suggested schedule:
```
#!/bin/zsh

CURRENT_USER=$(stat -f %Su /dev/console)
defaults delete "/Users/$CURRENT_USER/Library/Preferences/fr.jeremyb.sumb.plist" schedulerHours
killall -9 "SUMB"

```