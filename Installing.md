# Installing RequestPolicy

## latest version

Usually you simply want to install the **latest version** and keep **up-to-date**. In that case you simply need to install the add-on via one of the provided [**distribution channels**](Downloading).

## other methods

* [installing **archived versions**](#archived-versions) (official ones), disabling auto-updates
* [installing **self-build versions**](#self-build-versions)

related / see also:

* working with Firefox **profiles**, see [mozillazine wiki](http://kb.mozillazine.org/Profile_Manager) and [mozilla support](https://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles)
* working with **mozrunner**, see [here](Working-with-the-Source-Code#running-firefox-and-rp-with-mozrunner) and [here](Setting-up-a-development-environment#running-firefox-and-rpc-with-mozrunner) (TODO: clean up)

### archived versions

Be sure to [disable update checks for the RP add-on](http://kb.mozillazine.org/Updating_extensions#Disabling_update_checks_for_individual_add-ons_-_Advanced_users) if you want to keep using the older version.

### self-built versions

If you've built your own version of RequestPolicy [1], the generated XPI file is _not_ signed [2]. You've got the following options to be able to use or test RequestPolicy:

* use [SeaMonkey](https://www.seamonkey-project.org/), which does not enforce signing
* install Firefox Nightly or Developer Edition and set `xpinstall.signatures.required` to `false` [2: [FAQ](https://wiki.mozilla.org/Add-ons/Extension_Signing#FAQ)]
* use an [unbranded build](https://wiki.mozilla.org/Add-ons/Extension_Signing#Unbranded_Builds)

## references

* [1] [Building the add-on](Building)
* [2] [Extension Signing](https://wiki.mozilla.org/Add-ons/Extension_Signing), mozilla wiki