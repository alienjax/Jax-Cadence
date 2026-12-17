# Jax Cadence for macOS

A fast, lightweight, and modern macOS utility designed to batch extract album cover images from the Apple Music database and embed them directly into your audio files for safekeeping. This addresses a bug in Music and iTunes, where they either fail to save images or don't embed the images in the files at all. Artwork can also be removed from file to save space. Free version is limited to process 100 tracks at a time.

<img src="https://github.com/alienjax/Jax-Cadence/blob/main/Screenshots/side.png">

## Features
* **Lightning Fast:** Batches AppleScript commands locally to process tracks instantly.
* **Batch Download Artwork** "Download to File" option will download all selected files' artwork to a folder. Format can be PNG, or JPEG, and quality can be chosen in settings.
* **Scan Your Entire Library for Missing Art** Choose art from Apple Music library and embed in albums.
* **Smart Row of Icons** Now alert you for non-square album covers, Low resolution images, Apple Music artwork mismatch, album artist not matching artist, whether track is downloaded and low bitrate music.
* **Modern & Seamless:** Modern macOS style Translucent, borderless window with smooth state animations.
* **Smart Placeholders:** Automatically falls back to custom art if a track has no embedded cover.


<img src="https://github.com/alienjax/Jax-Cadence/blob/main/Screenshots/table.png">


## Download & Installation

1. Go to the https://github.com/alienjax/Jax-Cadence/releases page.
2. Download the latest **`Jax Cadence.zip`** file.
3. Unzip the file and drag **Jax Cadence.app** into your **Applications** folder.

### ⚠️ First-Time Launch (Gatekeeper Bypass)
Because this app is distributed directly without an Apple Developer certificate, macOS will block it on the first launch. 

If you get messages such as **Jax Cadence Not Opened**, "Apple could not verify Jax Embedder is free of malware", "Developer cannot be verified" or "App is damaged and can't be opened.". Go to Settings, open **Privacy & Security**, and you'll see a message **Jax Cadence was blocked to protect your Mac**. Click on **Open Anyway**. You'll get a prompt for your password, enter your password and your Mac will launch the app.

--------------------------------------------------------------------
If macOS Says "App Is Damaged And can't Be Opened"
--------------------------------------------------------------------
If macOS tagged the file with a download "quarantine" flag, you can clear 
it in seconds using Terminal:

1. Open Terminal (Press Command + Space, type "Terminal", hit Enter).
2. Type the following command followed by a space:

   xattr -d com.apple.quarantine 

3. Drag "Jax Cadence.app" from Finder directly into the 
   Terminal window to auto-fill its exact path.

   (It will look something like this:
    xattr -d com.apple.quarantine /Applications/Jax\ Cadence.app)

4. Press Enter and open the app!

--------------------------------------------------------------------
IMPORTANT: Granting Apple Music Permissions
--------------------------------------------------------------------
When you click **Embed Artwork** for the first time:

1. macOS will show a prompt asking for permission to control **Music.app**.
2. Click **OK** or **Allow**.

* If you accidentally click **Don't Allow**:
  Go to System Settings -> Privacy & Security -> Automation 
  and turn ON the toggle under **Jax Cadence**.

