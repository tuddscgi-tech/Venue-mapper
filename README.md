# Fishing Venue Mapper — Integrated Next Build

This build extends the preserved GitHub Starter baseline with:
- Depth-zone vertex placement restricted to mapped surface polygons whose subtype includes `Water`.
- A depth colour preview based on mapped zone depth.
- A stored transition-width parameter (ft) for future interpolation work.
- Multiple venue peg records (name, image coordinates, direction, casting range).
- JSON export format version 2 including gradient settings and pegs.

## Limitations in this build
- Water-boundary checks currently validate depth polygon vertices, not full polygon clipping; polygon edges can still cross outside the water polygon.
- Depth colours are zone-based, not a continuous calculated gradient surface yet.
- Pegs are basic location/direction/casting records; sectors, access restrictions and local peg-specific feature overrides are not implemented.
- This is an incremental build and needs browser regression testing before production use.

Open `index.html` locally or deploy the folder to GitHub Pages/Netlify.
