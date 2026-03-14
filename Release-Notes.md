No commits are tagged yet — rough timeline of what has been accomplished.

## 03/2026

### Features
- added option for auto-hide/show behavior when mousing over the edge of the screen in Zen Mode, require tweaking the css file to enable (described in README)
- fade-in and fade-out animation when toggling the sidebar

## 09/2025

### Features
- Native support for toggling sidebar — toggles UI directly, removed dependency on UserChrome Toggle Extended
- Support for "show sidebar" (main maintainers don't use this; support would mostly need to be community-driven going forward)
- Utilized `::before`/`::after` background HTML element for a fully relative-scale urlbar background — improves look and feel with perfect alignment between Sideberry tabs and URL bar

### Bugs
- Occasional clipping of URL icon-box visible on Mozilla pages in Zen Mode (edge case, related to native sidebar toggle)

## 08/2025

### Features
- Created new userChrome.css theme with the URL bar built into the sidebar
- Added project to GitHub with essential configuration supporting top URL bar
- Implemented UserChrome Toggle Extended addon integration
- Set `Ctrl+Alt+C` as default keybind to toggle both the navigator toolbox and Sideberry together
- Removed UserChrome Toggle Extended dependency, adding native support for toggling UI on sidebar hidden
- Added security alerts, especially useful when the UI is hidden
- Aligned all icons between Sideberry, urlbar, and nav header
- Added subtle horizontal divider between nav header and URL/tabs for easier scanning
- Explored padlock transitions and hiding (decided to leave alone for now)
- Alignment touch-ups on various elements
- Noted gotcha behavior around missing notifications in README

### Bugs
- Re-added UserChrome dependency for stability — native support has race conditions with Firefox's UI that may be solvable with CSS tricks or reworking the toggle strategy on subelements of navigator toolbox rather than the entire toolbox
- Notifications need handling — applied `position: absolute` on the notification container as a stopgap; appears in the tab area overlayed on a higher-priority layer
- `identity-icon-text` in some contexts (e.g. chrome/extension settings) now hidden to prevent blocking the URL bar