# Store card pictures

One 1280×720 PNG per module, shown on a site's Add Module card (drawn 16:9, cropped to fill). Each catalog entry points at its picture here:
`https://raw.githubusercontent.com/Pluggin-Software/chesapeake-modules/main/thumbnails/{Name}.png`.

They are drawn from `card.html`: a fragment of a nautical chart (depth contours and soundings, chart magenta for the buoy), the module's Font Awesome Free icon and its name. Each module's chart comes from its name, so a re-render gives the same picture.

To make one, open `card.html?name=Module%20Title&icon=fa-icon-name` (add `&kind=integration` for a connector, which reads "Chesapeake integration") in Chrome at 1280×720, or headless:

    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --allow-file-access-from-files \
      --virtual-time-budget=3000 --window-size=1280,720 --screenshot=Name.png "file://$PWD/card.html?name=Title&icon=chair"

`card.html` links the Familjen Grotesk / IBM Plex Mono stylesheet and Font Awesome Free from an Estuaries checkout by absolute `file://` path; change those two lines to match your machine.

Icons: Font Awesome Free (https://fontawesome.com), CC BY 4.0. Fonts: Familjen Grotesk and IBM Plex Mono, SIL Open Font License 1.1.
