# Nachos AI

A chat, work and code assistant for Windows. It can use two kinds of AI models, and you pick one
for each chat:

- **Cloud models at NVIDIA**: large, smart and fast. They need a free NVIDIA key (the app shows you
  how to get one). Your messages to these models go to NVIDIA.
- **Models on your PC**: private and work offline. They are downloaded once during setup and run on
  your graphics card.

You can use either one, or both.

![Nachos AI home screen](screenshots/home.png)

| Chat with web search | Cloud and local models side by side |
| --- | --- |
| ![A chat answer with web sources](screenshots/chat.png) | ![The model picker with NVIDIA and on-this-PC models](screenshots/models.png) |

| Pictures made on your PC |
| --- |
| ![The Images page](screenshots/images.png) |

## How to download and install

**You need:** Windows 10 or 11 (64-bit). No admin rights, no account and no Java needed.

1. **Download the installer.**
   Open [the latest release](https://github.com/BekirBM/nachos-ai-releases/releases/latest),
   scroll down to **Assets**, and click **`NachosAI-Setup-<version>.exe`** (about 28 MB).
   If your browser says the file isn't commonly downloaded, choose **Keep**.

2. **Run it.**
   Open the downloaded file. Windows may show a blue box saying it protected your PC, because the
   app isn't signed yet: click **More info**, then **Run anyway**.

3. **Install.**
   Click through the installer. Leave **Start the Nachos AI backend when I sign in** ticked if you
   want scheduled tasks to run. At the end, keep **Open Nachos AI** ticked and click **Finish**.

4. **Set up models on your PC** (the first time the app opens).
   - Pick a chat model: **Best answers** needs a graphics card with 8 GB or more, **Faster and lighter** works on
     smaller ones.
   - Optionally tick **Make images on this PC** (about 12.5 GB more; made for NVIDIA RTX 50 cards).
   - Click **Install** (or **Check and continue** if there is nothing to download). Downloads come from the official sources and are checked. Anything already
     on your PC is kept, not downloaded again.
   - Large downloads take a while. Click **Continue in the background** to start using the app
     right away; the progress shows under your chats.

5. **Add the free NVIDIA key** (optional, but recommended).
   The next screen walks you through it:
   1. Click **Open the NVIDIA key page**.
   2. Type your email, click **Next**, and sign in or create a free NVIDIA account.
   3. Click **Generate API Key**, give it any name, and click **Generate**.
   4. Copy the key (it starts with `nvapi-`; NVIDIA shows it only once).
   5. Paste it into the app and click **Check and save**.

   The key stays on your PC (in Windows Credential Manager) and is only ever sent to NVIDIA.
   No key? Click **Skip, use only this PC**. You can add one later in **Settings → Cloud models**.

That's it. Start a chat and pick a model from the menu next to the send button.

## Updates

When a new version comes out, a banner appears in the app. Click **Update now**: the app downloads
the new version, checks it, installs it and opens again. Your chats, settings and models are kept.
To check yourself: **Settings → Check for updates**.

On version 1.0.0 or 1.0.1? Download and run the latest installer from this page once. After that,
updates are one click.

## Uninstall

**Windows Settings → Apps → Installed apps → Nachos AI → Uninstall.** It asks whether to delete your
chats and settings too (the default is no). Downloaded models are kept.

## Something wrong?

- **"Backend not connected"**: close the app and open it again from the Start menu.
- **A download stopped**: open **Settings** and click **Try again**. It carries on where it was.
- **The key is refused**: copy it again from the NVIDIA page, with no spaces, and make sure it starts
  with `nvapi-`.
