### What's a Declarative Device Management (DDM) update?

Apple is pushing DDM heavily now, and most MDM solutions fully support these declarations. I treat DDM like a classic configuration profile, but the key advantage is real-time status reporting without waiting for the traditional 15-minute check-in cycle.

In the past, when enforcing an update via a classic MDM command or profile, you only knew the Mac received the payload, then you just had to hope it worked. With DDM, the device actively sends telemetry back, giving you granular updates like "Downloading," "Pending download," or "Pending install due to low battery." Here are [a few examples](https://github.com/jeremy4971/sumb_public/wiki#declarative-device-management-ddm) of DDM configurations across different MDMs.

### How does an enforced software update work?
[Apple's documentation](https://support.apple.com/guide/deployment/install-and-enforce-software-updates-depd30715cbb/web) covers the full technical specification in detail.

<img width="600" alt="apple-update-workflow" src="https://github.com/user-attachments/assets/72314852-86b6-4b3f-ade6-d576faf5476a" />

### What is SUMB, and what does it do?

SUMB is essentially a lightweight countdown timer for your menu bar. It doesn't perform system tasks directly, but rather gives the end user clear context when a DDM software update is scheduled.

The actual background processes, including checking, downloading, installing, and restarting, are handled entirely by macOS, ensuring SUMB never interferes with native OS update workflows.

### Do SUMB notifications replace native macOS/DDM prompts?

SUMB doesn't replace native Apple prompts, it supplements them by matching their style.

Since standard DDM notifications can be sparse and easy for users to overlook, SUMB provides predictable delivery visibility. To keep the experience consistent, match SUMB's messaging to Apple's native wording. You can also restrict SUMB alerts to the final two or three days of the countdown, leaving native notifications to handle the initial window.

### SUMB displays "Preparing update..." in the menu bar, but nothing seems to happen. Why?

The installation may be pending due to background activity or system constraints, such as low battery, insufficient storage, or an ongoing download. Currently, SUMB cannot report the exact status or reason for a pending installation.

<img width="600" alt="apple-update-workflow" src="https://github.com/user-attachments/assets/8c627059-9b77-49c0-9427-7c643a000661" />

### Why does the app icon look like the standard System Settings icon?

SUMB uses this icon so its notifications closely mirror native Apple update prompts, providing a familiar experience for end users.

### Notifications disappear after a few seconds instead of staying on screen.

Persistent alert banners cannot be enabled programmatically by an app on macOS. To make notifications stay on screen until dismissed, configure the alert style via System Settings or deploy [a notification payload through your MDM](https://github.com/jeremy4971/sumb_public/wiki#managed-notification).

![notification settings](https://github.com/jeremy4971/sumb_public/blob/main/screenshots/notification-settings.png)

### Could you add an option to hide the Quit action in the context menu?
I originally planned to add it, but since I’m aiming for Custom App Store (VPP) compatibility down the road, Apple's guidelines actually require an explicit Quit button.

### I can't quit the app, it keeps reappearing in the menu bar.

SUMB is managed by a LaunchAgent that automatically restarts the app if closed. To stop or restart the application for testing or maintenance, use the following commands to unload or load the agent :

```bash
CURRENT_USER=$(stat -f %Su /dev/console)
USER_ID=$(id -u "$CURRENT_USER")

# Unload LaunchAgent
sudo launchctl bootout gui/$USER_ID /Library/LaunchAgents/fr.jeremyb.sumb.plist

# Load LaunchAgent
sudo launchctl bootstrap gui/$USER_ID /Library/LaunchAgents/fr.jeremyb.sumb.plist

```

### Do you accept feature requests?
You're welcome to suggest ideas! Just keep in mind that I maintain this app for free in my spare time (and actually pay out-of-pocket for Apple certificates). As a result, I only implement features that fit my own needs or make sense for the overall direction of the app.

### Will this project be maintained in the future?

As long as I rely on SUMB for my own fleet management, I will maintain it. Note that I’m quite happy with how the app looks and functions right now. I don't see any new features worth adding that wouldn't just overcomplicate things for the sake of customizability. For the next few months, I'll just be sticking to bug fixes.

### My security team is reluctant to deploy this.

You can share [this security notice](https://github.com/jeremy4971/sumb_public?tab=security-ov-file#security-practices) with them. It summarizes what SUMB does and does not do from a technical and permissions perspective.
