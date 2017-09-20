## Event Metadata
* Example data: [LD39 node from API](https://api.ldjam.com/vx/node/get/32802?pretty)
* **event-start** = (start time in ISO-8601 format)
* **event-end** = (end time in ISO-8601 format)
* **can-create** = "item/game" (Allow any user to create a node of this type under this node. Strictly enforced by API.)
* **can-theme** = 1 (Enables theme UI)
* **can-publish** = 1 (Enables UI to allow users to publish games. API is happy to publish regardless.)
* **can-grade** = 1 (Enables UI to allow users to place votes, API checks this meta before adding/removing votes.)
* **event-finished** = 1 (Also enable UI for voting, to show the completed results)
* **event-theme** = selected theme, once a theme is selected (Displayed in header-whatsup)
* **theme-mode** = (General UI driver value that selects theme stages and controls indicating some of the event stages)
  * 1 = Theme Selection (API allows theme/idea/add+remove)
  * 2 = Theme Slaughter (API allows theme/idea/vote)
  * 3 = Theme Fusion
  * 4 = Theme Voting (API allows theme/list/vote)
  * 5 = Theme Voting closed: LD is active, Show ON NOW: and theme in header-whatsup 
  * 6 = Header shows "PLAY+RATE NOW:", and shows theme
  * 8 = Header shows "RESULTS:"
* **theme-idea-limit** = Integer used by API to limit the number of suggestions a user can put in. Default if unset is 3
* **theme-page-mode-N** 
  * There are up to 5 pages for theme voting, 1-5. **theme-page-mode-N** is
    * 0 / not present = there is no page with this index
    * 1 = Round is active. UI presents voting options for this voting round.  (API only allows page votes for this setting)
    * 2 = Round has ended. UI shows results but does not present voting UI.
* **theme-page-name-N** - If present, replace the default "Round N" name for a theme voting page.
* **grade-NN** = (Name of grade for a specific index)
* **grade-NN-optional** = 1 (when a grade can be opted out of)
* **event-group-slug-N** (Not apparently used)
* **event-group-name-N** (Not apparently used)

## Game Metadata
* **cover** = Image to use on the games page (path to image on static content site)
* **hover-cover**/**cover-hover** = (Apparently incomplete feature)
* **link-NN** = Link with given index
* **link-NN-tag** = Tag id (node specifying link type) for link with given index
* **grade-NN-out** = 1 (to opt-out of a specific category)

## User Metadata
* **avatar** = Image to use as an avatar (path to image on static content site)
* **real-name** = Used by the site to replace the user's name, but doesn't appear to be settable on the site at the moment.

## Other Metadata
* Root node (1) values
  * **featured** = event node id (This selects the event to use for a lot of other processes on the site)