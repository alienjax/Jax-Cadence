# Trusting Jax Cadence

Jax Cadence asks a lot of you. You have to open it past a macOS warning, then let it control the Music app and edit your audio files. This page sets out exactly what it does with that access, what it sends over the internet, and how you can check all of it yourself.

_Last updated: December 2026_

## Why macOS warns you

Jax Cadence is distributed directly, without a paid Apple Developer ID, so it isn't notarized: Apple hasn't run its automated malware scan on it. macOS shows the same "developer cannot be verified" warning for every app distributed this way. The warning means Apple hasn't checked the app, not that anything was found in it. The [README](README.md) shows how to open it the first time.

Only download Jax Cadence from this repository's [Releases](https://github.com/alienjax/Jax-Cadence/releases) page. A copy from anywhere else could have been changed.

## What it does on your Mac

- **Reads your Music library** to list your tracks. It reads it through Apple's own iTunesLibrary framework, which can't change it.
- **Controls the Music app** to follow what you select there and read your tracks' details and artwork. It writes to them only when you use a command that does.
- **Changes your audio files only when you tell it to:** embedding artwork, saving in the Tag Editor, Rename Sequentially, Find & Replace. Most changes can be undone with Edit › Undo. In Finder mode it also keeps a copy of a file's original artwork before it first changes it, so Reset to Original Image can put it back.
- **Never deletes your music files.** Removing files from its list leaves them on your Mac untouched.
- **Isn't sandboxed**, because it has to control Music and edit audio files wherever they are. Like any app from outside the App Store, it can reach the files your account can. This page describes everything it actually does with that.

## Permissions it asks for

| Permission | Why | If you say no |
|---|---|---|
| **Automation › Music** | To read and write your tracks' details and artwork through Music | Music mode can't see what you select in Music or change your tracks |
| **Accessibility** (optional) | To open the Lyrics tab of Music's Get Info window, and to read the artist or album chosen in Music's column browser | Only those two things stop working |
| **Files and Folders** (if macOS asks) | To read and write audio files kept in Desktop, Documents or Downloads, or on an external drive | Files there can't be read or changed |

You can turn any of these off at any time in **System Settings › Privacy & Security**.

## What goes over the internet

Nothing, unless you use one of these features. When you do, only what's listed here is sent:

| Feature | What's sent | Where |
|---|---|---|
| Online artwork search, and Automate's Lookup & Save Apple Artwork | Artist and album names | Apple's iTunes Search, MusicBrainz and Cover Art Archive, and Discogs. The Search Internet tab opens Google's or Bing's image search, whichever you chose in Settings. |
| Lyrics search, and Automate's Lookup & Save Lyrics | Song title, artist and album | LRCLIB (lrclib.net). The Search Internet tab opens a Google search for the song's lyrics. |
| Online AI enlargement (optional, and off until you add your own API key) | The artwork you're enlarging | Only the service you choose: Google Gemini, OpenAI, Stability AI, Clipdrop, OpenRouter or Claude |

- The built-in Real-ESRGAN enlarger runs entirely on your Mac.
- The artwork and lyrics windows load their tabs' small icons from Google's icon service. Only the websites' names are sent.
- API keys you add are kept in your Mac's Keychain and sent only to the service they belong to.
- Registration is checked on your Mac. Your email and code are never sent anywhere, and the link to get a code simply opens in your web browser.
- Jax Cadence has no analytics, tracking, ads, crash reporting or accounts, and it doesn't check for updates on its own.

## Check it yourself

Jax Cadence isn't open source, so you can't read its code. You don't have to take this page's word for any of it, though:

1. **Check the download.** Each release lists its SHA-256 checksum. In Terminal, run `shasum -a 256 ~/Downloads/Jax\ Cadence.zip` and compare the result with it.
2. **Scan it.** Upload the .zip to [VirusTotal](https://www.virustotal.com) and dozens of antivirus engines will check it.
3. **Watch its connections.** A firewall app such as [LuLu](https://objective-see.org/products/lulu.html) (free) or Little Snitch shows every connection an app makes. Jax Cadence makes them only when you use the features above, and only to the places listed.
4. **Review its permissions** in System Settings › Privacy & Security, and turn off any you don't want.

## Removing it

Drag Jax Cadence from Applications to the Trash. For a complete removal, also delete:

- `~/Library/Application Support/com.eon.jax.cadence`, which holds the copies of original artwork and the list caches it keeps
- `~/Library/Preferences/com.eon.jax.cadence.plist`, which holds its settings
- any AI keys you added: open Keychain Access and search for `com.eon.jax.cadence`

## Questions

Email **jax.embedder@gmail.com**. To report a security problem privately, see [SECURITY.md](SECURITY.md).
