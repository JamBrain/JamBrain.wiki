## Event Metadata
* **event-start** = (start time in ISO-8601 format)
* **event-end** = (end time in ISO-8601 format)
* **can-create** = "item/game" (Type that can be created, enforced by the API)
* **can-theme** = 1 (enable theme UI)
* **event-theme** = selected theme, once a theme is selected (Displayed in header-whatsup)
* **theme-mode** = (General UI driver value that selects theme stages and controls indicating some of the event stages)
  * 1 = Theme Selection
  * 2 = Theme Slaughter
  * 3 = Theme Fusion
  * 4 = Theme Voting
  * 5 = Theme Voting closed: LD is active, Show ON NOW: and theme in header-whatsup
  * 6 = Header shows "PLAY+RATE NOW:", and shows theme
  * 8 = Header shows "RESULTS:"
* **theme-page-mode-N**
* **theme-page-name-N**
* **grade-NN** = (Name of grade for a specific index)
* **grade-NN-optional** = 1 (when a grade can be opted out of)


## Game Metadata
* **cover** = Image to use on the games page (path to image on static content site)
* **hover-cover**/**cover-hover** = (Apparently incomplete feature)
* **link-NN** = Link with given index
* **link-NN-tag** = Tag id (node specifying link type) for link with given index
* **grade-NN-out** = 1 (to opt-out of a specific category)

## Other Metadata
* Root node (1) values
  * **featured** = event node id (This selects the event to use for a lot of other processes on the site)