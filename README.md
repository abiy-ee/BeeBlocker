BeeBlocker Security

A browser extension that blocks ads, trackers and unwanted redirects, with a compact monochrome design. Available for Firefox and Chromium-based browsers (Edge and Chrome).

Features

Protection

Blocks a set of popular ad and tracker networks.
Anti-redirect: stops popups, closes unwanted ad tabs, and returns the original tab if it gets hijacked.
Warns about suspicious pages based on their address and content.
Warns about risky download links.
Handles YouTube ads (fast-forwards them and presses the skip button).

User control

Block element: click an ad or banner to hide it on that site.
Pause per site: useful when a login or payment page breaks.
Your own blocked domain list, with export and import.
Three sensitivity levels: Low, Medium, High.

Interface

Floating panel that can be dragged, made transparent, or minimized to an icon.
Block counts per site and in total.
Notifications with five sound options, which can be turned off.
Picture-in-Picture button (Edge and Chrome).
Languages: Indonesia, English, Melayu, Español, العربية, 中文, 日本語.
Highlights
Privacy: no data is collected or sent to any server.
Transparent: plain JavaScript, HTML and CSS, with no minification, build step or third-party libraries.
Flexible: each main protection can be switched on or off.
Cross-browser: built on Manifest V3.
Manual installation

Download and extract the package for your browser.

Firefox 140+: open about:debugging#/runtime/this-firefox, choose Load Temporary Add-on, then select manifest.json.
Edge: open edge://extensions, turn on Developer mode, then choose Load unpacked.
Chrome: same as Edge, via chrome://extensions.

After installing, refresh any tabs that are already open.

Permissions
Permission	Purpose
<all_urls>, webRequest, declarativeNetRequest	Block and count ad and tracker requests
tabs, webNavigation	Detect and close redirect tabs
activeTab	Scan the current page from the popup
storage	Save settings and counts
notifications	Report blocked redirects
Limitations
Not every ad or redirect can be blocked, as the built-in rule list is still small.
Phishing detection is heuristic and does not replace antivirus software.
Network block counts are estimates.
Some text is not translated yet.
The panel does not appear on built-in browser pages or extension stores.
Feedback

Found an ad or redirect that got through? Open an Issue with the site address, what you clicked, and your browser.

Author

Bee
