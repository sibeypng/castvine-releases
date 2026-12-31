# Castvine help

[Back to the download page](README.md)

The same help is inside Castvine too: **Help** in the side bar.

## What the dashboard tells you

**At the top**

- **Waiting for OBS:** Castvine is ready. Press Start Streaming in OBS. (If you picked another app in Setup, Castvine shows its name here instead of OBS.)
- **OBS is sending:** your stream is reaching Castvine. It shows the speed and how long you've been live.
- **ON AIR / OFF AIR:** ON AIR means at least one platform is getting your stream.

**On each platform's card**

- **Ready:** connected and switched on. It goes live when you do.
- **Connecting:** Castvine is reaching the platform.
- **Sending:** you're live there.
- **Trying again in … s:** the platform dropped or turned the stream away. Castvine tries again on its own, sooner at
  first, then every 30 seconds. The others keep going.
- **Off:** you switched it off, so it isn't getting your stream. The switch works right away, even while you're live: off stops that platform at once (Castvine asks first), and on starts it.
- **Not set up yet:** press the gear on the card to connect it.

## A platform keeps saying "Trying again"

- **Your key may have changed.** Platforms sometimes make a new stream key (on Rumble, pressing the circle arrows beside
  the key does this). Press the gear on the card and paste the new key. For Twitch, sign in again.
- **YouTube, a new channel:** YouTube makes a new channel wait up to 24 hours before its first live stream.
- **Rumble, X and Facebook need one more press every stream.** After you start streaming, press **Start stream** in
  Rumble Studio; **New Livestream**, then **Go Live**, in X's Live Studio; and **Go live now** on Facebook's live
  page. Castvine reminds you on the card.
- The **What's happened** list on the dashboard says what went wrong and when.

## YouTube says "Preparing stream" and never goes live

- **Check Stream health in YouTube Studio first.** If it says Excellent or Good, YouTube is getting your stream from
  Castvine, and the stream itself is fine.
- **After a drop, YouTube can get stuck.** When your stream drops and comes back, YouTube ends the broadcast you were
  on and starts a new one. Sometimes the new one stays on "Preparing stream", even with Auto-start on.
- **The fix:** on YouTube's card in Castvine, switch YouTube **off** (Castvine asks first), wait about **20 seconds**,
  then switch it back **on**. YouTube gets a fresh start and the broadcast goes live. Your other platforms keep going
  the whole time.
- **Still stuck a minute later?** Stop streaming in OBS, wait a few seconds, and start again. Every platform blips
  for a few seconds.
- **After the fix, your YouTube stream is a new video.** The part before the drop stays as its own video on your
  channel.

## OBS isn't reaching Castvine

- **Is Castvine running?** It has to be running before you press Start Streaming. Look for its icon in the tray by
  the clock. To have it ready every time, switch on **Start Castvine with Windows** in Settings.
- Open **Streaming Apps** in Castvine and check the OBS profile you stream with is set up. If it isn't, press
  **Set up OBS for me**.
- In OBS, make sure you're on that same profile (OBS's **Profile** menu).
- If Castvine says OBS's remote control is off, close OBS and press the button again. Castvine then changes the
  setting with OBS closed.

## Streamlabs Desktop and other apps

Castvine can't change Streamlabs' settings for you, so it gives you two lines to paste instead. Open **Streaming Apps**,
pick your app, and follow the steps there. The lines only work on your own PC.

## Closing the window vs. Quit

- **Closing Castvine's window** doesn't stop anything. Castvine keeps sending from the tray (the icon by the clock).
- **Quit** is in the tray icon's menu. If you're live, Castvine asks first, because quitting stops your stream on every
  platform.
- While you're live, Castvine keeps your PC from going to sleep.

## Your keys and privacy

- Your stream keys are kept in Windows' own Credential Manager, on your PC. Castvine only ever shows their last four
  characters.
- Castvine has no account. Each key only goes to its own platform. Besides the platforms, the only place Castvine
  contacts is GitHub, to check for updates.

## Undo the OBS change

Open **Streaming Apps** and press **Undo**. OBS goes back to how it was. If OBS is streaming or recording, stop it first. Close OBS
first if you can: while OBS is open, its remote control stays on.

## Uninstall

Windows **Settings → Apps → Installed apps** (on Windows 10: **Apps & features**) **→ Castvine → Uninstall**.

- Uninstalling puts your OBS back how it was, and stops Castvine starting with Windows. Close OBS first, so
  its remote control can be switched off too.
- Tick **Also delete my saved keys and settings** to remove those too. Left unticked, they stay, ready if you install
  Castvine again.

## Report a problem

Email **sibeypng@gmail.com** with what happened, what Castvine showed (a screenshot helps), and which platforms you
stream to. Never send your stream keys.

**Attach a report:** in Castvine, open **Help → Report a problem** and press **Save a report**. It saves one text file
on your Desktop with your Castvine and Windows versions, which platforms are set up, and Castvine's recent log, and
File Explorer opens with it selected. Your stream keys are blanked out. Attach that file to your email.
