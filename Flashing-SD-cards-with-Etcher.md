Historically, flashing SD cards has been a bit of a pain in the @$$. The open-source project [Etcher](https://github.com/resin-io/etcher) aims (and succeeds) in making the whole process a lot easier and eliminates the possibility of accidentally wiping your hard drive. That said, **it's still recommended you unplug any other SD cards or USB flash or hard drives to avoid accidentally selecting them as the target and overwriting their contents.**

## Installing Etcher

Click the blue download button at [etcher.io](https://etcher.io/).

#### Linux (e.g. Ubuntu)

Run the following in a terminal, entering your password when it asks:

```bash
unzip ~/Downloads/etcher*.zip # Unzip the download
sudo mkdir /usr/local/bin/etcher # Make a folder in /usr/local/bin to keep the executable in
sudo mv ~/Downloads/etcher*.AppImage /usr/local/bin/etcher # Move the executable there
sudo chmod u+x /usr/local/bin/etcher/etcher*.AppImage # Make the file executable
/usr/local/bin/etcher/etcher*.AppImage # Run the program
```
(You'll need to press Enter to run the last line.) When it asks you if you'd like to add a desktop shortcut, say yes. Then you'll be able to launch it like any other program on your computer.

#### Windows

You're lucky: it's just a standard installer. You should still switch to Linux though.

#### macOS

Also just a standard program. You can run it directly from the mounted image or copy it to your Applications folder.

## Flashing an image

1. Click the *Select image* button.
2. Navigate to where you saved the image file (likely in ~/Downloads) and choose it.
3. If you unplugged all other removable storage devices (as recommended above), then your desired memory card should be selected already. If for some reason it isn't, go ahead and select it now.
4. Click *Flash!*
5. Once it finishes, eject the card from your computer and you're good to go.

Side note: Etcher can handle an image file in both a compressed (ending in `.zip` or `.tar.gz`) or uncompressed (likely ending in `.img`) state, so you don't need to bother uncompressing it.