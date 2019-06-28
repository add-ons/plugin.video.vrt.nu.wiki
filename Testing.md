# Testing the latest code

It is not that hard to test the latest master branch code for testing or when improving the VRT.NU add-on.

## Test the master branch (or any other branch)
By far the easiest way to test the latest and greatest code is by downloading the master branch ZIP archive.
You can do this from the GitHub project page using the **Clone or download** button and clicking **[Download ZIP](https://github.com/pietje666/plugin.video.vrt.nu/archive/master.zip)**.

This also works for other branches, just switch to the user and branch you are interested in, and download the ZIP file using the same process and button as above.

## Test from your local tree (with changes)
If you have the project cloned locally, like this:

    $ git clone git@github.com:pietje666/plugin.video.vrt.nu.git
    $ cd plugin.video.vrt.nu/

First make sure you have the latest copy in your cloned directory.

    $ git checkout master
    $ git pull --rebase origin master

### Make a zip package on Linux
If you made any changes and you want to test those (on Linux), you can make a zip package by doing:

    $ make

This will perform some basic sanity checks of your (modified) code and then creates a new zip package.

### Make a zip package on Windows
If you made any changes and you want to test those (on Windows), you can make a zip package by doing:

    > powershell Build-Zip.ps1
or

    > pwsh Build-Zip.ps1

## Transfer, install and test

Finally you can transfer this zip package to your Kodi system (if needed).

    $ scp -rp plugin.video.vrt.nu-1.6.0-fd627b8.zip root@kodi01:

And install it in Kodi:

**Settings** » **Add-ons** » **Install from zip file**

### Tip: Semi-automating zip package installation

An easy way to install a zip file on a remote Kodi system is by running:

    $ ssh root@kodi01 kodi-send -a InstallFromZip

This will pop up the "Install from zip file"  window so you can select the right zip package and install it with ease.

## Reloading the VRT NU add-on before testing

In Kodi the best way to test a new version of the add-on is by loading another add-on first, and then return to the VRT.NU add-on. This guarantees the add-on is started afresh.