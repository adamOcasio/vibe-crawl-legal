# vibe crawl legal pages

Public pages for the vibe crawl NYC app, served by GitHub Pages:

- Privacy policy: https://adamocasio.github.io/vibe-crawl-legal/privacy/
- Terms of use: https://adamocasio.github.io/vibe-crawl-legal/terms/
- Support (the home page, the App Store's Support URL): https://adamocasio.github.io/vibe-crawl-legal/
- Get the app: https://adamocasio.github.io/vibe-crawl-legal/get/ forwards to the public TestFlight link
  (`https://testflight.apple.com/join/Da4VhdAN`). Existing printed QR codes use the original site’s /get/ address. Keep that address working and change only
  where `get/index.html` sends people (its three links), for example to the App Store listing at launch.

Their sources are `PRIVACY_POLICY.md` and `TERMS_OF_USE.md` in the app's (private) repository; change
each page together with its source.

Rebuild a page after changing its source:

```sh
python3 build_policy.py <app repository>/PRIVACY_POLICY.md privacy/index.html
python3 build_policy.py <app repository>/TERMS_OF_USE.md terms/index.html "Terms of use" "The rules for using the vibe crawl app, with no tolerance for objectionable content or abusive users."
```
