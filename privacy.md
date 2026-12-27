<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Privacy Policy · BeeBlocker Security</title>
<style>
:root{color-scheme:dark}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:#0a0a0a;color:#b8b8b8;font:16px/1.75 "Segoe UI",system-ui,sans-serif}
header{position:relative;overflow:hidden;padding:88px 24px 56px}
header::before{content:"";position:absolute;right:-300px;top:-300px;width:600px;height:600px;border-radius:50%;background:repeating-radial-gradient(circle,transparent 0 23px,#262626 23px 24px);animation:pulse 9s ease-in-out infinite}
header::after,.line{content:"";position:absolute;left:0;right:0;bottom:0;height:1px;background:linear-gradient(90deg,#222 35%,#fff 50%,#222 65%) 0 0/300% 100%;animation:flow 5s linear infinite}
.wrap{position:relative;max-width:760px;margin:auto}
h1{color:#fff;font:400 clamp(34px,7vw,56px)/1.15 Georgia,serif;margin:12px 0}
header p{max-width:520px}
main{padding:24px 24px 64px}main.wrap{max-width:808px}
nav{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:24px}
a{color:#fff;text-underline-offset:3px}
nav a{text-decoration:none;font-size:13px;border:1px solid #2c2c2c;border-radius:20px;padding:4px 14px;transition:background .2s,color .2s}
nav a:hover,nav a:focus-visible{background:#fff;color:#000}
section{border:1px solid #222;border-radius:12px;background:#101010;padding:24px;margin-bottom:14px;scroll-margin-top:16px;transition:border-color .3s,transform .3s;animation:rise .7s ease both}
section:nth-of-type(2){animation-delay:.08s}section:nth-of-type(3){animation-delay:.16s}section:nth-of-type(4){animation-delay:.24s}section:nth-of-type(n+5){animation-delay:.32s}
section:hover{border-color:#555;transform:translateY(-2px)}
h2{color:#fff;font:400 22px Georgia,serif;margin-bottom:10px}
ul{padding-left:18px}li{margin:6px 0}b{color:#fff;font-weight:600}
.table{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{text-align:left;vertical-align:top;padding:10px 12px 10px 0;border-bottom:1px solid #222}
th{color:#fff}
code{font:13px Consolas,monospace;color:#fff;overflow-wrap:anywhere}
footer{text-align:center;font-size:13px;color:#777;padding-bottom:40px}
@keyframes flow{from{background-position:150% 0}to{background-position:-150% 0}}
@keyframes pulse{50%{transform:scale(1.08)}}
@keyframes rise{from{opacity:0;transform:translateY(18px)}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>
<header>
<div class="wrap">
<div>BeeBlocker Security</div>
<h1>Privacy Policy</h1>
<p>What the extension handles, where it stays, and how you remove it.</p>
<p><small>Last updated: December 27, 2026</small></p>
</div>
</header>
<main class="wrap">
<nav aria-label="Sections">
<a href="#summary">Summary</a><a href="#processed">Processing</a><a href="#stored">Storage</a><a href="#delete">Deletion</a><a href="#permissions">Permissions</a><a href="#contact">Contact</a>
</nav>
<section id="summary">
<h2>Summary</h2>
<p><b>BeeBlocker does not collect, sell or share your data.</b> The developer receives nothing, and the extension has no server, analytics or advertising.</p>
</section>
<section id="processed">
<h2>Information processed on your device</h2>
<p>To do its job, the extension checks the addresses of pages and requests, and inspects page content to find ads, popups, suspicious pages and risky links. This happens inside your browser. Page content is not stored or sent anywhere.</p>
</section>
<section id="stored">
<h2>Information stored by your browser</h2>
<ul>
<li><b>Settings:</b> switches, language, your blocked domain list and the sites where you paused protection.</li>
<li><b>Block statistics:</b> block counts and the names of the websites where something was blocked.</li>
<li><b>Hidden elements:</b> which page elements you chose to hide on each website.</li>
<li><b>Panel preferences:</b> position, transparency, sensitivity and sound.</li>
</ul>
<p>Settings are kept in the browser’s synced storage. If browser sync is on, your browser provider may copy them to your other devices under that provider’s privacy policy. The other items are kept in local storage.</p>
</section>
<section id="delete">
<h2>Deleting your data</h2>
<ul>
<li><b>Reset counter</b> clears the block statistics.</li>
<li><b>Restore elements</b> removes hidden elements for the current website.</li>
<li>Removing the extension deletes the data it stored in that browser.</li>
</ul>
</section>
<section id="permissions">
<h2>Permissions</h2>
<div class="table">
<table>
<tr><th>Permission</th><th>Purpose</th></tr>
<tr><td>Access to all websites, <code>webRequest</code>, <code>declarativeNetRequest</code></td><td>Block and count ad and tracker requests</td></tr>
<tr><td><code>tabs</code>, <code>webNavigation</code></td><td>Detect and close unwanted redirect tabs</td></tr>
<tr><td><code>activeTab</code></td><td>Scan the current page from the popup</td></tr>
<tr><td><code>storage</code></td><td>Save the items listed above</td></tr>
<tr><td><code>notifications</code></td><td>Tell you when a redirect is blocked</td></tr>
</table>
</div>
</section>
<section id="contact">
<h2>Changes and contact</h2>
<p>Updates to this policy will be published on this page with a new date. Questions can be sent by <a href="https://github.com/abiy-ee/BeeBlocker/issues">opening an issue on GitHub</a>.</p>
</section>
</main>
<footer>BeeBlocker Security</footer>
</body>
</html>
