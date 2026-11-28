# gSnap development

### Installation from Source

Even an everyday user may wish to install the latest version from GitHub. It's
easy:

1. Clone the repository to a folder of your choice.

```shell
git clone https://github.com/GnomeSnapExtensions/gSnap.git
```

2. Install dependencies.

   You will need to [install NodeJS](https://nodejs.org) on your
   system to run the build tool.
   After installing Node, install the build dependencies:
   
   ```shell
   npm ci
   ```

   On Fedora 45 Workstation, install the build tools first if needed:

   ```shell
   sudo dnf install nodejs npm glib2-devel zip
   ```
   
3. Build and install
   Then, you can run the installation script to install to 
   `$HOME/.local/share/gnome-shell/extensions/gSnap@micahosborne`.
   
   ```shell
   npm run install-extension
   ```

4. Log out and log back in, then enable the extension:

   ```shell
   gnome-extensions enable gSnap@micahosborne
   ```

   Fedora 45 Workstation uses Wayland. `Alt`+`F2`, `r` cannot restart GNOME
   Shell on Wayland; logging out and back in is required to load updated code.


The build process involves two steps:
1. The Typescript compiler transpiles .ts files into .js files
2. Rollup bundles the compiled js files into "**extension.js**" and "**prefs.js**", which are the main required files for a Gnome Shell extension.

Both can be configured by editing **tsconfig.json** and **rollup.config.js**

### Development cycle

Generally, 

1. Code
2. Run `npm run gen-schemas` (if you modified [the schema](/src/schemas/org.gnome.shell.extensions.gsnap.gschema.xml))
3. Run the `npm run install-extension` command to build and install the extension.
4. Log out and back in to load the updated extension on Wayland.

### GNOME Shell 51 compatibility

The metadata lists `"51"`, which covers 51.1 and other 51.x releases according to
the [GNOME Shell version format](https://gjs.guide/extensions/overview/anatomy.html#shell-version).
The [GNOME Shell 51 porting guide](https://gjs.guide/extensions/upgrading/gnome-shell-51.html)
was checked against the extension: it uses a synchronous `disable()`, does not
set the removed St `vertical` property, and does not pass animation arguments to
popup menu `open()` or `close()`. Its actor event signals remain supported in 51.

After installation on Fedora 45 / GNOME Shell 51.1, check:

1. Enable gSnap and open its panel menu and preferences.
2. Drag a window into a zone, switch layouts with shortcuts, and try the
   configured modifier keys and window animations.
3. Create, rename, split, resize, and save a layout.
4. If multiple monitors are available, check previews and snapping on each.
5. Disable and re-enable gSnap, then repeat snapping and inspect the Shell log
   for errors using the command below.

### Dependency management
Every dependency is handled by npm. To add a new "dev" dependency:

```shell
npm add -D "<dependency>"
```

### To view the logs
```shell
journalctl /usr/bin/gnome-shell -f -o cat
```


### Submitting to review
To obtain the ZIP archive for review, simply run;

```shell
npm run pack
```
