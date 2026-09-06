Bug reports are welcome. This page is about making yours land — the difference between a report that gets fixed and one that sits open is almost always whether there's a log attached.

## Before you file

1. **Check the [open issues](https://github.com/actuallyniaxx/GR33N/issues) first.** Some are already known and being worked on. If yours is one of those, adding a log to the existing issue is far more useful than opening a new one.
2. **Know which version you're on.** It's on the GR33N title screen.
3. **Try it twice.** Some failures are intermittent by nature — sign-in in particular. "It failed once" and "it fails every time" are different bugs.

## What a useful report has

- **What you did**, in enough detail that someone else could do the same thing.
- **What happened**, and what you expected instead.
- **PS3 or RPCS3?** This matters more than you'd think. Several problems only exist on real hardware, and knowing which side you're on narrows the search a lot.
- **Ethernet or WiFi**, and roughly what your connection is like.
- **Which game**, if it's game-specific.
- **A log.** Everything below is about this.
- A photo of the screen, if there's something to see. A photo of the TV with a phone is completely fine.

## Capturing a log

GR33N has no screen to print to — launched from the XMB there is no terminal. So it sends its log over the network, and you run a small receiver on a PC to catch it.

### 1. Get the receiver

It's in the repository, at `tools/gr33n-server.py`. You don't need to build anything — [download the source](https://github.com/actuallyniaxx/GR33N/archive/refs/heads/main.zip) or clone the repo. It needs **Python 3** and nothing else.

### 2. Run it

From the root of the repository:

```sh
python3 tools/gr33n-server.py
```

On Windows there's a `server.bat` that does the same thing.

> [!IMPORTANT]
> **On Windows, run it in Windows — not in WSL.** WSL2 sits behind a NAT and the console's discovery broadcast never reaches it. This bites people compiling GR33N on their own especially, because everything else about their setup is in WSL.

You should see it announce itself and start waiting. It listens on **UDP port 9330**.

> [!TIP]
> The first time you run it, Windows Firewall will almost certainly ask whether to allow it. Say yes, and make sure **Private networks** is ticked. If you clicked the wrong thing the first time, the server will sit there forever seeing nothing — that's the most common reason this appears not to work.

The PC and the console have to be on the **same network**. Discovery is a broadcast; it doesn't cross routers, VPNs or guest networks.

### 3. Reproduce the problem

Start GR33N. Within a second or two the server should print that it found the console, and then start filling with lines. That's it — just use GR33N normally until the problem happens.

You do **not** need to turn on the Debug setting. Debug only adds the on-screen overlay with bitrate, packet loss and decoder state; the log is sent regardless, from the moment the app starts. Turning it on is still worth doing if you can photograph the overlay at the moment things break — those numbers say a lot.

### 4. Find the file

Every run writes a new file:

```
logs/gr33n-YYYYMMDD-HHMMSS.log
```

relative to wherever you started the server. Timestamps in it are seconds since the server started, not wall-clock time — for reading a session, what matters is how long after the previous thing something happened.

The file is flushed on every line, so even if the console freezes hard and you have to pull the plug, everything it managed to say is already on disk.

### 5. Attach it

Drag the `.log` straight into the GitHub issue box. Don't paste it inline — these run to thousands of lines and it makes the issue unreadable.

If it's a long session and you know roughly when things went wrong, saying so ("it froze around the 4-minute mark") saves a lot of scrolling.

## What's actually in a log

Worth knowing before you post one publicly.

**What is not in it:**

- **Your Microsoft account tokens.** The access, refresh and ID tokens, and the Xbox `userToken` and `gsToken`, are replaced with their byte count before the line is sent — you'll see `"access_token":"<1847 bytes>"` and nothing more.
- **Your password.** It never touches the console in the first place.
- **The stream encryption keys.** Released builds compile the WebRTC layer at INFO level; key material is only printed at DEBUG, which isn't what ships.

**What is in it:**

- **Your console's local IP address**, and **its public IP address** — the latter appears in the ICE candidates GR33N negotiates with. This is the one to think about. It's the same address every website you visit already sees, but it's yours, and a GitHub issue is public and permanent.
- The ICE credentials for that one session, and the DTLS fingerprint. Both die with the session and are worthless afterwards.
- Which xCloud region you connected to.
- Some of your library — the catalogue dump includes a sample of the raw response, so game titles can appear.

None of that is dangerous, but if your public IP in a public issue bothers you, either search-and-replace it before attaching, or say so in the issue and send the log another way. Nobody will think less of you for it.

## Not a bug, but you'd still like it

Feature requests go in the same tracker — open an issue and say what you'd want and why. "Why" matters more than it sounds: knowing what you're actually trying to do often turns out to have a better answer than the specific feature.

Something that isn't going to change:

- **CJK languages in the interface.** The built-in font is a 5×7 bitmap covering Latin characters. Japanese, Chinese, Korean and Russian aren't a translation job, they're drawing a whole alphabet. Your *games* can be in any of those; the menus can't.
- **Anything that needs a subscription you don't have.** GR33N is a client. If Xbox Cloud Gaming won't stream to you, GR33N can't make it.