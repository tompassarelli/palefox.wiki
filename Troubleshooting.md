### Notifications Hidden When UI Toggled
**Issue**: Permission notifications (location, microphone, camera) may be hidden when the UI is toggled off.

**Context**: This affects situations where websites request permissions while in distraction-free mode.

**Workaround**: Toggle the UI back on and retry the action to see missed notifications.

### UserChrome Toggle Extended Not Responding
**Issue**: The extension hotkey may not trigger UI toggling.

**Workaround**: Click/hotkey the address bar then retry. 

### I see only the URL bar but the sidebar is hidden, can't seem to reset it correctly.

**Issue**: The sidebar got deactivated by toggling a sidebar panel, which by default in firefox is not joined with the urlbar component, so the state becone desynced. 

Workaround: try toggling the sidebar with any sidebar panel (sideberry, history, etc) and then try the userchrome toggle extension hotkey to resync state. Ultimately the sidebar can be active or inactive, and userchrome can be active or inactive.  