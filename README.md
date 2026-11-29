# Fishing Venue Mapper — V4.1 Peg Workspace Build

## Corrected venue model
A venue is the container. Each peg is an independent mapping workspace with its own photograph, mapped features, fish-stock data, and depth-visualisation settings. Peg maps are not coordinates on a shared image.

## Use
- Open `index.html` in a browser or publish the repository root with GitHub Pages.
- Enter a venue name.
- Peg 1 starts the workspace. Upload the photograph for that peg.
- Use **Add peg** to create additional independent peg workspaces. Switch using the peg selector.
- Switching pegs saves the current peg's data in memory; export/save the venue JSON to preserve the full package.
- **Export venue JSON** exports the venue with all peg images and data embedded.

## Package
Each peg includes a separate image reference/data, image dimensions, feature polygons, fish-stock records and gradient settings. Peg-local polygons are relative to that peg's photograph.

## Limitations
This is a development build. Polygon clipping to water boundaries and true continuous depth interpolation remain incomplete. Legacy single-peg JSON files are not automatically converted by this build. Large photographs can make JSON exports large.
