FF3 TWEAKS v2.0 — Windows + iPhone PWA starter

CONTENTS
- index.html: companion app source
- manifest.webmanifest: install metadata
- sw.js: basic offline cache
- icon-192.png / icon-512.png: app icons

RUN / INSTALL
1. Extract ZIP on Windows.
2. Preview index.html in a browser.
3. To install on iPhone, host all files on an HTTPS static host.
4. Open the HTTPS address in Safari on iPhone.
5. Tap Share -> Add to Home Screen.

DNS LIMITATIONS
The DNS Benchmark compares browser DoH lookup response times for Cloudflare and Google.
It does not change iOS DNS settings, does not measure Roblox game ping, and cannot guarantee
that the fastest resolver for one lookup is best for Roblox. DNS changes on iOS Wi-Fi are
made in Settings > Wi-Fi > (i) > Configure DNS. Cellular DNS generally requires a DNS app
or configuration profile. The app does not silently install profiles or alter device settings.

NETWORK TEST LIMITATIONS
The stability test makes repeated HTTPS requests to Cloudflare's trace endpoint.
It reports browser-to-endpoint round-trip timings, average, successive variation, and failed
requests. It is not ICMP ping, packet-level loss measurement, or Roblox server latency.
Run tests under the same Wi-Fi conditions and avoid background downloads when comparing.

NO GAME MODIFICATIONS
This app does not inject into Roblox, read Roblox memory, change game files, or add/replace
Roblox textures, shaders, assets, or visual effects.
