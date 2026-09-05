<html>
<body>
<!--StartFragment--><html><head></head><body>
<p align="center">
<img src="https://raw.githubusercontent.com/actuallyniaxx/GR33N/main/docs/logo.png" width="500">
</p>
<p align="center">
<strong>GR33N</strong> is a standalone, open-source Xbox Cloud Gaming (xCloud) client for the PlayStation 3.
</p>

<p>It isn't a browser and it isn't a wrapper. GR33N speaks WebRTC directly to the xCloud servers, decodes the H.264 stream on the console's own hardware, draws it through the RSX, and sends your pad upstream at 60 Hz.</p>
<h2>Start here</h2>

  |  
-- | --
Download the [latest release](https://github.com/actuallyniaxx/GR33N/releases/latest) | The .pkg you install on the console
Install and controls | In the README
Reporting a problem | How to file a useful issue, and how to capture a log
Open issues | What's known to be broken right now
Building from source | PSL1GHT, the five dependencies, and the tests


<h2>What you need</h2>
<ul>
<li>A PlayStation 3 with homebrew enabled (CFW or HEN), firmware <strong>3.55 or newer</strong></li>
<li>An Xbox account with a subscription that gives you <strong>Xbox Cloud Gaming</strong> — without it there is nothing to stream, and no homebrew changes that</li>
<li>A network connection. WiFi works fine in practice; Ethernet is the safer bet on a busy line</li>
</ul>
<p>RPCS3 runs GR33N too, which is useful for testing without powering up a console.</p>
<h2>Frequently asked</h2>
<p><strong>Do I need to type my Microsoft password into the PS3?</strong>
No, and you can't. GR33N uses Microsoft's device-code flow: the console shows a short code, you type it at the address on screen from your phone or PC, and what ends up stored on the console is a permission you can revoke at any time from your Microsoft account.</p>
<p><strong>Why is the audio behind the video?</strong>
On purpose, and it's the single biggest limitation right now — see <a href="https://github.com/actuallyniaxx/GR33N/issues/2">#2</a>. There's a buffer keeping the audio aligned with the video's own jitter buffer. It means GR33N is a poor fit for rhythm games, or for competitive games you play by ear.</p>
<p><strong>My picture went black but the sound kept going.</strong>
Known, and it's the one being worked on — <a href="https://github.com/actuallyniaxx/GR33N/issues/1">#1</a>. It only happens on real hardware, never on RPCS3. If you can capture a log of it happening, that genuinely helps: see <a href="https://github.com/actuallyniaxx/GR33N/wiki/Reporting-a-problem">Reporting a problem</a>.</p>
<p><strong>Are the triggers really analogue?</strong>
Yes. L2 and R2 send real pressure, not on/off. GR33N asks the pad for pressure reporting at startup; if your pad refuses — some third-party clones do — they fall back to working as 100 % buttons.</p>
<p><strong>Can I change the game language?</strong>
Yes, independently of the interface language. Settings has both: the interface is English or Spanish (that's all the built-in font covers), and games can be any of 15 locales. Asking for a language doesn't force one, though — a game that isn't dubbed into it will start in whatever it has.</p>
<p><strong>Which region should I pick?</strong>
Leave it on Automatic unless you have a reason. If you want to check, the region picker measures a real round-trip to each data centre and shows you the numbers, so you can pick on evidence rather than on which name sounds closest.</p>
<p><strong>Where are my settings stored?</strong>
Next to the application, in <code>config.cfg</code>. Deleting it resets everything to defaults. <code>token.dat</code>, alongside it, is your sign-in — delete that one and GR33N will ask you to sign in again.</p>
<h2>About the project</h2>
<p>GR33N is built on <a href="https://github.com/rmrf404/green-nx">green-nx</a> by rmrf404, the xCloud client for the Nintendo Switch, and was inspired by <a href="https://github.com/Day-OS/green-vita">green-vita</a> by Day-OS. Full third-party licences are in <a href="https://github.com/actuallyniaxx/GR33N/blob/main/CREDITOS.md">CREDITOS.md</a>.</p>
<p>Licensed under the <strong>GPL-3.0</strong>. GR33N is an independent homebrew project and is not affiliated with or endorsed by Microsoft, Xbox, Sony, or PlayStation.</p></body></html><!--EndFragment-->
