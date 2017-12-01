## Dependencies

## Install Basic Dependencies
[Install Chocolatey](https://chocolatey.org/install), the package manager for Windows.

Install [Meteor](https://www.meteor.com/),
```
choco install meteor
```

and then install yarn and node-gyp for future usage.
```
meteor npm install -g yarn node-gyp
```

## Install node-canvas module dependencies:

1. `choco install -y python2 gtk-runtime microsoft-build-tools libjpeg-turbo` (may require sudo/Administrator).
2. You will need the [cairo](http://cairographics.org) library which is bundled in GTK. Download the GTK 2 bundle for [Win32](http://ftp.gnome.org/pub/GNOME/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip) or [Win64](http://ftp.gnome.org/pub/GNOME/binaries/win64/gtk+/2.22/gtk+-bundle_2.22.1-20101229_win64.zip). Unzip the contents in `C:\GTK`.

## Install other dependencies listed on `package.json`
```
meteor yarn
```

## Start the app
```
meteor yarn start
```

In case you want to start the app manually, make sure to include settings, port and database properly.

Assuming you want to run meteor on port 3050, with mongo running up on localhost:27018, and [a settings file](https://github.com/vanila-io/wireflow/blob/master/settings.json), your code will look like following,

```
MONGO_URL=mongodb://localhost:27018 meteor --port 3050 --settings settings.json
```