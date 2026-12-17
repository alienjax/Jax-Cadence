# Jax Cadence for macOS

A fast, lightweight, and modern macOS utility designed to batch extract album cover images from the Apple Music database and embed them directly into your audio files for safekeeping. This addresses a bug in Music and iTunes, where they either fail to save images or don't embed the images in the files at all. Artwork can also be removed from file to save space. Free version is limited to process 100 tracks at a time.

<img src="https://github.com/alienjax/Jax-Cadence/blob/main/Screenshots/side.png">

## Features
* **Artwork Scanner:** Artwork tools to scan for numerous image problems, such as fringe lines, albums with mismatched artwork, artwork that don't match Apple Music, artwork that's too large or tool small, non-square, missing art and others. In addition there are scans for file and track issues.
* **Artwork Search:** Search all fields with RegEx or the fields directly with over 50 fields to choose from. Search over 50 fields no available in Apple Music. Jax Cadence also allows you to edit all editable fields which aren't available in Apple Music.
* **Tag Editor** Comprehensive Tag Editor with sections for Images, Editable Fields and Computed Fields. All Editable Fields are available for editing, including all images. 
* **Artwork Studio** Jax Cadence includes an inline Cover Art Studio to edit images at all stages of the app. The Cover Art Studio has options to resize artwork with Lanczos, Bicubic, Bilinear, as well as AI scaling with included Real-ESRGAN or login to any AI of your choice for scaling. The Transform section includes options to crop, rotate, skew and perspective modification, as well as automatic keystone correction and removal of fringe lines. The Enhance section provides an Enhance slider, Reduce Noise and Remove JPEG Artifacts.You can also manually adjust color with the color adjuster available in apps like Preview.
* **Batch Download Artwork** "Download to File" option will download all selected files' artwork to a folder. Format can be PNG, or JPEG, and quality can be chosen in settings.
* **Smart Row of Icons** Now alert you for non-square album covers, Low resolution images, Apple Music artwork mismatch, album artist not matching artist, whether track is downloaded and low bitrate music.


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

