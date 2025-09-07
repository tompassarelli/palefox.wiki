Additional information not on the github readme. Roadmap is listed first, then releases (not tagged yet). 

Roadmap 
- [ ] achieve the goal with native CSS of "hiding the sidebar, hides the UI" without extension dependency
  * eliminate the sync issues currently at times caused by accidently toggling the sidebar rather than the ext.
  * easier to install
  * easier to maintain
- [ ] support surfacing permission access notification requests while the UI is hidden

Probably Not
* ~support basing "vertical tabs" enabled option, versus horizontals tabs enabled~ there's a branch, takeaway: Firefox' horizontal tab mode (even though fennec is a vertical tab UI) from my efforts is easier to base from as a transform target, I don't yet see a gain of function in supporting "vertical tab" mode
* supporting "enable sidebar" when activated in firefox
  * I might have a use to this, but hotkeys seem able to do everything needed here

Things that probably some would find nice, that I don't have a need for
* moving the sidebar to the right side

Release v1.22
- [x] utilize a ::before or ::after background html element for a fully relative scale scaling urlbar background (rather than a cascading set of :has conditions every 10 pixels), pop-out window overflows beyond sidebar like Zen
  * improve look and feel (perfect alignment between sideberry tabs and url bar)
  * improve css performance


Release v1.21

- [x] align all icons between sideberry, urlbar, and nav header
- [x] add a subtle horizontal divider between nav header and url/tabs for easier scanning

Release v1.2

- [x] bug: readded userchrome dependency for stability, native support currently has race conditions with firefoxs UI that seem solveable with some CSS tricks possibly, or re-working the toggle strategy on subelements of navigator toolbox, rather than the entire toolbox.
- [x] bug: discovered that notifications are a thing that needs handling, just slapped position absolute on the notification container and it sort of works! it should appear in the tab area, overlayed on a higher priority layer. So far seems okay.
- [x] readme: noted some gotcha behavior that could arise from missing notifications


Release v1.1

- [x] userchrome toggle extended dependency removed, adding native support for toggling UI on sidebar hidden
- [x] added security alerts, especially useful when the UI is hidden
- [x] alignment touch up on some elements
- [x] explore padlock transitions and hiding, currently the author prefers leaving it alone for now
- [x] bug: identity-icon-text in some contexts is now hidden, i.e chrome/extension settings, to prevent blocking url bar

Release v1.0

- [x] implement https://addons.mozilla.org/en-US/firefox/addon/userchrome-toggle-extended/
- [x] create a new userChrome.css theme with the url bar built-into the sidebar
- [x] set `ctrl+alt+c` by default to toggle both the navigator toolbox and sideberry together

Release v0.9

- [x] add project to github, essential configuration supporting top url bar