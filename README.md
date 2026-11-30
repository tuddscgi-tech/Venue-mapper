# Fishing Venue Mapper

This build is based on the restored working peg-management baseline, with the venue/peg workspace relocation retained.

## Venue export
- **Export venue ZIP** creates a portable ZIP containing `venue.json` and separate JPEG files in `images/`.
- The ZIP reduces the overhead caused by embedding JPEGs as base64 inside JSON (the JPEGs themselves are not recompressed).
- **Load project** accepts this build's ZIP package or legacy JSON venue exports.
- ZIP entries use the uncompressed ZIP storage method for broad compatibility and a lightweight built-in ZIP implementation.
- Save project remains a standalone JSON backup.

No peg management, drawing, or mapping behaviour was intentionally changed in this update.
