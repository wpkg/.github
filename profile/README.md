# WPKG for Windows

[WPKG](https://wpkg.org/) lets administrators install, update and remove software on Windows workstations using XML files on a central share. For example, you can define a browser package once, add it to a classroom profile and assign that profile to every PC in the room. When `wpkg.js` runs on a PC, it checks what is installed and applies the changes that profile requires.

**We maintain an independent archive of WPKG and related projects.** We preserve source code and release history so they remain available when the original hosting sites go offline. We also fix compatibility issues, document builds and run tests on current systems.

## Find the right repository

| Repository | What you can do with it |
| --- | --- |
| [wpkg-js](https://github.com/wpkg/wpkg-js) | Run the deployment script with Windows Script Host. Start with the [example packages, profiles and hosts](https://github.com/wpkg/wpkg-js/tree/master/examples). |
| [wpkg-gui](https://github.com/wpkg/wpkg-gui) | Build the Windows service that runs WPKG at startup and the desktop application that configures it. |
| [wpkgexpress](https://github.com/wpkg/wpkgexpress) | Browse Brian White's original web interface and its [archived releases](https://github.com/wpkg/wpkgexpress/tags) through `v1.0-r12`. |
| [wpkg-express-ng](https://github.com/wpkg/wpkg-express-ng) | Maintain an existing installation of the Probesys fork of wpkgExpress. |
| [wpkg-php](https://github.com/wpkg/wpkg-php) | Import and generate WPKG configuration files in PHP. |
| [libwpkg.js](https://github.com/wpkg/libwpkg.js) | Read hosts, profiles and packages from WPKG XML files in Node.js. |

## Original projects and sources

The [WPKG documentation](https://wpkg.org/Documentation) covers deployment and configuration. The original SourceForge repository has separate source trees for the [deployment script](https://svn.code.sf.net/p/wpkg/code/wpkg/) and the [Windows client](https://svn.code.sf.net/p/wpkg/code/wpkg-client/).

Brian White published [wpkgExpress on Google Code](https://code.google.com/archive/p/wpkgexpress/). Where only [release archives](https://code.google.com/archive/p/wpkgexpress/downloads) survived, we reconstructed snapshots and recorded the download URL and checksum in each commit. The original Probesys forge is offline, but you can still browse the [Probesys source tree from 2014](https://github.com/wpkg/wpkg-express-ng/tree/ef52f71a6cd075efc730bc85baf40d04d9db9a35).

For fixes to the code we maintain, open an issue in the relevant repository above. [WPKG Express 2](https://github.com/anklimsk/wpkg-express-2) is a separate project. If your installation uses the `ParseDatabases` queue, see its [issue tracker](https://github.com/anklimsk/wpkg-express-2/issues).
