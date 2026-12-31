<p align="center"><img src="logo.png" width="96" alt="Castvine"></p>

<h1 align="center">Castvine</h1>
<p align="center"><b>Stream once. Go live on Twitch, YouTube, Kick, Rumble, X, Feednom and Facebook at the same time.</b><br>
Free. No account, no servers to set up, no monthly fee.</p>

---

## Download

**[Download Castvine for Windows](https://github.com/sibeypng/castvine-releases/releases/latest)**

On that page, under **Assets**, click the file that ends in **`_x64-setup.exe`**. That's the only one you need: the
other files are for Castvine's own updates. Ignore the two "Source code" files: GitHub adds them by itself.

You need Windows 10 or 11 (64-bit), and OBS Studio or Streamlabs Desktop.

## Windows may warn you, and that's expected

Castvine isn't signed with a paid certificate yet, so Windows doesn't know who made it and shows a warning the first
time:

1. **Your browser** may say the file "isn't commonly downloaded". Choose **Keep**. In Edge it's under the three dots
   beside the file. If Edge then asks again, click **Show more**, then **Keep anyway**.
2. **"Windows protected your PC"** appears when you open it. Click **More info**, then **Run anyway**.
3. If Windows says **Smart App Control** blocked it, there is no "Run anyway". Castvine isn't signed yet, so it only
   runs with Smart App Control turned off (Windows Security, App & browser control). That's your choice to make.

After that, it installs like any other app. No admin password is needed: it installs just for you.

## What it does

- **Set up once.** Pick your platforms and connect each one. Twitch is a sign-in; for the others you copy a stream key
  (and for Kick, X, Feednom and Facebook, an address) from the site. Castvine shows you where.
- **Sets up OBS for you.** It changes where the OBS profile you pick sends your stream: to Castvine, which sends it on
  to all your platforms. Your scenes, sources and other settings stay the same. If OBS's remote control is off,
  Castvine also switches it on, with a password, so it can update OBS while OBS is open.
- **Sets OBS's quality, if you want.** On the Internet page, **Apply this to OBS** sets the quality to suit your upload
  speed.
- **Undo puts back what Castvine changed in OBS** (on the Streaming Apps page). If OBS is busy, Castvine asks you to
  stop or close it first. Remote control switches off again only with OBS closed.
- **Press Start Streaming in OBS** and Castvine sends it to every platform you switched on, at once.
- **Keeps going.** If one platform drops, Castvine reconnects it on its own while the others carry on.
- **Stays out of the way.** It sits in the tray and uses almost nothing until you go live.
- **Updates itself.** When a new version is out, a card appears in Castvine's side bar. It never updates while you're
  live.

## Need help?

See the **[help page](HELP.md)**.
