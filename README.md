# Fishing Venue Mapper — V4.3

## Changes in V4.3
- Fish stocks are venue-level data shared by every peg, not peg-local data.
- Legacy V4.2 exports with peg-local stock records are migrated on import (the first populated legacy stock record is preserved).
- Depth vertices may snap onto the water boundary; points on the water boundary are accepted as valid.
- Depth point validation now occurs after snapping, so a near-edge tap can snap to the water boundary before validation.
- Fish Stocks panel is placed near the venue and peg workspace at the top of the sidebar.
- ZIP exports retain separate peg images and store fish stocks at venue level in `venue.json`.

## Use
- Open `index.html` in a browser or publish the repository root with GitHub Pages.
- Enter a venue name and add the individual peg photographs.
- Each peg has its own photo and independent surface, depth, bottom, weed, canopy, habitat and obstacle map.
- Fish stocks and stocking history belong to the venue and are shared across pegs.
- Export the venue ZIP to preserve the data and photographs together.

## ZIP package
`venue.json` stores venue metadata, venue fish stocks and peg spatial data. Photos are stored separately in `images/` and referenced from the JSON.

## Limitations
- Continuous depth interpolation/gradient is not implemented; the existing depth-zone colour preview remains.
- This is a development build. The depth-boundary snapping fix needs browser testing on mobile and desktop.
