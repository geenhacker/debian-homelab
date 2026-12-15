# Setting up the operating system (Debian Linux) on the homelab

## Installing Debian

Installing Debian on your server consists of the following steps:
1. Acquiring the Debian ISO from [the Debian project](https://debian.org) (or, if you want to fetch the ISO through the Tor network, visit [the Onion site](http://5ekxbftvqg26oir5wle3p27ax3wksbxcecnm6oemju7bjra2pn26s3qd.onion/) of the Debian project).
Once the ISO has been acquired, you need to write the ISO to a removable medium (like a USB-stick or a CD-rom). **Warning**: doing so will delete all data present on the removable medium, so be sure to back up all your data before overwriting it with the ISO image.
You can use tools like Rufus to write the ISO to a USB, but there are plenty of other viable alternatives.
1. Once the ISO image has been written to the removable media, insert it into the machine you would like to convert to your home server. **Important**: make sure all important data on the machine is backed up, because overwriting the OS will irreversibly delete all data present on the old OS!
1. Follow the steps indicated by the machine. Make sure to select _encrypted harddrive_ when it asks for harddrive encryption. This is necessary to ensure that the data on the machine stays safe as long as the machine is turned off.
1. Make sure to deselect all package installations revolving around a desktop environment, since it will just take up unnecessary extra space. The server will mainly be text-based. Turn on all settings applicable for server on the same menu (_SSH_ is an absolute must, _web server_ in case you want to serve your own websites, though installing them by default isn't a bad idea though).
