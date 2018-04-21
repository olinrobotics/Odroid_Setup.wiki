Historically, flashing SD cards has been a bit of a pain in the @$$. The open-source project [Etcher](https://github.com/resin-io/etcher) aims (and succeeds) in making the whole process a lot easier and eliminates the possibility of accidentally wiping your hard drive. That said, **it's still recommended you unplug any other SD cards or USB flash or hard drives to avoid accidentally selecting them as the target and overwriting their contents.**

## Installing Etcher

#### Debian-based Linux (e.g. Ubuntu)

Run the following in a terminal, entering your password when it asks:

```bash
echo "deb https://dl.bintray.com/resin-io/debian stable etcher" | sudo tee /etc/apt/sources.list.d/etcher.list
sudo apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 379CE192D401AB61
sudo apt-get update
sudo apt-get install etcher-electron
```
You can then find Etcher in the "start menu" like you would any other application on your computer.

#### macOS and Windows

Go to [etcher.io](https://etcher.io/) and click the blue download button at the top of the page. Then install it like you would any other program.

## Flashing an image

1. Click the *Select image* button.
2. Navigate to where you saved the image file (likely in ~/Downloads) and choose it.
3. If you unplugged all other removable storage devices (as recommended above), then your desired memory card should be selected already. If for some reason it isn't, go ahead and select it now.
4. Click *Flash!*
5. Once it finishes, eject the card from your computer and you're good to go.

Side note: Etcher can handle an image file in both a compressed (ending in `.zip` or `.tar.gz`) or uncompressed (likely ending in `.img`) state, so you don't need to bother uncompressing it.