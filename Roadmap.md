## Prioritized
- [ ] possibly copy Zen Browser style direction on light/dark mode, and see what can be done about theme detection such that frame-bg in sideberry changes based on css light-dark. Currently I have avoided doing this because it makes themes more difficult to support, so if we can identify non-system theme usage inside sideberry somehow this would be achievable. 

## Someday
- [ ] support surfacing permission access notification requests while the UI is hidden (expect this to work, have not recently tested)

## Probably Not
- [ ] support basing off "vertical tabs" option enabled, versus horizontals tabs enabled
  - tried in a branch, takeaway: Firefox's horizontal tab mode from my efforts is easier to base from as a transform target vs vertical tab mode, I don't yet see a gain of function in supporting "vertical tab" mode. 
    - The only benefit would be if mozilla ever merges the url bar into tab bar in "vertical tab" mode? but the  you have the problem of having two different panels/splitters anyway from what I noticed. So while the urlbar would be responsive in the "tab bar panel", we still have a seperate sidebar extension panel thats not part of the tab bar + url panel.
- [ ] support moving the sidebar to the right side

## Completed

- [x] alignment with 0.5px tolerance on the padlock icon and settings icon
- [x] achieve the goal with native CSS of "hiding the sidebar, hides the UI" without extension dependency
  * eliminate the sync issues currently at times caused by accidently toggling the sidebar rather than the ext.
  * easier to install
  * easier to maintain
- [x] supporting "enable sidebar" when activated in firefox (the additional button menu)
  * I might have a use to this, but hotkeys seem able to do everything needed here. turned out to be pretty easy to support so I went ahead and did it for now, but not likely to maintain if it gets harder