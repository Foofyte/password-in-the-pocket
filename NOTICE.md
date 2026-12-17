# Third-party notices

* `assets/js/fonts-data.js` contains bitmap glyph data (GLCD font 1, Font 2, Font 4) taken from the
  **TFT_eSPI** library by Bodmer (https://github.com/Bodmer/TFT_eSPI), the same library the firmware uses.
  The drawing routines in `assets/js/tft.js` are re-implementations of TFT_eSPI behaviour. Please review
  the TFT_eSPI repository's licence terms before making this repository public.
* All accounts, passwords and TOTP secrets in the simulator are fictional, demonstration-only data
  (the Base32 secret for the RFC 6238 test key is the public RFC test vector).
