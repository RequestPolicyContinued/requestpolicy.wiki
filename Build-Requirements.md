# Build Requirements

These are the requirements for being able to build RequestPolicy:

* [Node.js](https://nodejs.org/) (at least version 8.x)
* [npm](https://www.npmjs.com/)
* [GNU Make](https://www.gnu.org/software/make/)
* an internet connection to be able to download Node.js packages using NPM

If you're running a **Debian**-based system, you may use the following instructions:

* For Node.js follow the official [installation guide](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)

On Debian testing i.e. Buster and latter, you already have 
nodejs at 8.11.2~dfsg-1 . If you are on stretch look at Debian backports to get the latest build. 

See https://tracker.debian.org/pkg/nodejs and look at the columns on the left-hand side of the page to get a sense of the version numbers. This can be done with all packages. 

* For GNU make run `sudo apt-get install make`

## checking the installed version (optional)

This is an optional step, but might help if you run into any issues.

Run these commands:

* `node --version`
* `npm --version`
* `make --version`

Example output:

<pre>
$ <b>node --version</b>
v8.12.0
$ <b>npm --version</b>
6.4.1
$ <b>make --version</b>
GNU Make 4.1
Built for x86_64-pc-linux-gnu
Copyright (C) 1988-2014 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
</pre>