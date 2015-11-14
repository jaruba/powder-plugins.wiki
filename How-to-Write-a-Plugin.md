#### Testing Plugins Locally

First thing's first, let's make the testing ground for your new plugin. Plugins are installed in the `appdata` folder of each OS, so:

Windows - `%LOCALAPPDATA%/powder-player/plugins/`

OSX - `~/Library/Application Support/powder-player/plugins/`

Linux - `~/.config/powder-player/plugins/`

Powder Player will scan this folder for plugins on start-up, so for this testing scenario, you will need to create a plugin folder, name it `my-cool-plugin` in the plugins folder of your OS (mentioned above), if this new folder has a `index.js` file inside it, it will be loaded by Powder on start-up and act like any other installed plugin.

#### Introduction

Create a Github repo for your new plugin. Let's say this new repository is called `my-cool-plugin`.

Now create a `index.js`, this is the file that will be loaded by Powder Player on start-up.

A typical `index.js` should look like this:

```
helper = {
	id: 'my-cool-plugin',
	path: __dirname,
	pathBreak: window.pathBreak,
	appPath: process.execPath.substr(0,process.execPath.lastIndexOf(this.pathBreak)+1),
	nodeMod: this.appPath+'node_modules'+this.pathBreak,
}
module.exports = {
	init: function() {
		window.alert('test complete: plugin installed');
	},
	
	deInit: function() {
		window.alert('test complete: plugin uninstalled');
	}
};
```

Although all of this is optional, it is the recommended way of making a plugin. A plugin could just as well not have `helper`, `init()` and `deInit()` and it would still work fine.

The `init()` method, if found, will be loaded when the plugin has been installed and on every Powder Player start-up. The `deInit()` on the other hand, if found, will only be called when the plugin has been uninstalled.

`helper.pathBreak` will be `\` for Windows systems and `/` for Mac/Linux to help normalize paths across all Operating Systems.

As the plugin will be installed in a different location then the app itself, `helper.path` is the plugin folder path, `helper.appPath` is the app folder path and `helper.nodeMod` is the `node_modules` folder from the app.

If you want to load a module from Powder Player's installed modules, then you should use `require(helper.nodePath+'some-module-name')`

`helper.id` should be identical to the plugin repo name you choose, as this is required in order to use the plugin specific API.

It should be noted, that you can use the entire [JavaScript API of Powder Player](https://github.com/jaruba/PowderPlayer/wiki/JavaScript-API) by simply prepending `window.` to any of them.

#### Node Modules

Plugins can have their own `package.json` and their own node modules, this works like any other node.js scenario, simply `npm install` to the plugin folder and use `require([node-module-name])`.

In addition to this, you can also require node modules that are available in Powder Plugin (as mentioned above too) with `require(helper.nodePath+'some-module-name')`

#### Plugin specific API

```
mechanics = window.ui.mechanics;
```

#### Injecting CSS and Fonts

```
// presuming you have a font file in the root folder of your plugin
// to inject it in the player:
mechanics.injectFont(helper.id, 'icons.ttf');

// presuming you have a css file in the root folder of your plugin
// to inject it in the player:
mechanics.injectCSS(helper.id, 'style.css');
```


#### Creating a Main Menu button that triggers a Modal

The new button will show in the upper right corner of the main menu.

```
mechanics.addMainButton(helper.id, 'cool', 'Cool Button', 'printCoolMenu');

mechanics.createModal('cool', 'Cool Button');
```

The button itself will look like:

```
<a class="cool-button easy-modal-open" href="#cool-powder" onclick="window.plugins['my-cool-plugin']['printCoolMenu'](); return false" title="Cool Button">
	<i class="cool-icon"></i>
</a>
```

For this button to have an icon, you must inject a font pack (check [fontello](http://fontello.com)) and a CSS file that should include:

```
i.cool-icon:before {
	font-family: 'my-cool-plugin';
	content: "\E800";
	font-style: normal
}
```

For the Modal to work when you click this new button, you should also have a method called `printCoolMenu()` in your plugin that should look something like:

```
printCoolMenu: function() {
	$("#cool-list").html("");
	bookObj = JSON.parse(window.localStorage.bookmarks);
	generateBookmarks = '';
	generateBookmarks += '<div onClick="plugins['+helper.id+'].coolMethodOne(); $(\'.cool-animated-close\').trigger(\'click\'); return false" class="actionButton cool-item modal-item">Cool Button One</div>';
	generateBookmarks += '<div onClick="plugins['+helper.id+'].coolMethodTwo(); $(\'.cool-animated-close\').trigger(\'click\'); return false" class="actionButton cool-item modal-item">Cool Button Two</div>';
	$("#cool-list").html(generateBookmarks);
},
```

#### Opening a new window with your HTML file

Full description of `createWindow()`:

`window.utils.createWindow(helper.id, [html-filename], [window-options], cb);`

`[html-filename]` - the filename of the html file that should be in the root folder of your plugin

`[window-options]` - [NW.js window options](https://github.com/nwjs/nw.js/wiki/manifest-format#window-subfields)

`cb` - callback function that returns: `socket` and `newWindow` (object of the newly created window)

**index.js**

```
window.utils.createWindow(helper.id, 'my_file.html', {
	width: 500,
	height: 500
}, function(socket, newWindow) {
	socket.emit('first-message', { message: 'hello there!' });
	socket.on('response-message, function(webData) {
		console.log(webData.message);
		// will print "hello to you too!" to the console log
	});
});
```

**my_file.html**

```
<script>
port = window.location.href.split('#').pop();

var isWin = /^win/.test(process.platform);

if (isWin) var pathBreak = "\\";
else var pathBreak = "/";

var appPath = process.execPath.substr(0,process.execPath.lastIndexOf(pathBreak)+1);
var nodeMod = appPath+'node_modules'+pathBreak;

var io = require(nodeMod+'socket.io-client');
var socket = io.connect('http://localhost:'+port, {reconnect: true});

socket.on('first-message', function(webData) {
	console.log(webData.message);
	// will print "hello there!" to the console log
	socket.emit('response-message',{ message: 'hello to you too!' });
});
</script>
```