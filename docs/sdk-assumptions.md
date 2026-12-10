# SDK Assumptions

- The scaffold does not import the Even Hub SDK or make fake bridge calls.
- A future implementation will pin the SDK version and align min_sdk_version exactly.
- Each device capability will request only the permission it genuinely uses.
- Text and image layouts must be validated on a 576 x 288 G2 display.

## To Verify on Hardware

Simplified Chinese glyphs, tone-marked Pinyin characters, wrapping, and graceful fallback when a glyph is unavailable.
