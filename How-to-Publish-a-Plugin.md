So you've made a new plugin? Let's release it to the world then!

For this example, we will presume the author of the plugin has `jaruba` as the github user name, and the plugin repo is called `my-cool-plugin`.

First we will zip the plugin, keep in mind to not zip the plugin with the plugin folder too, only the root of the plugin folder and the folders inside it should be zipped. The zipped filename needs to be `plugin.zip`.

Release a new version in the plugin repo and tag it with `0.0.1` (the tag is important as we will also use it for the `version` field in `plugins.json`)

Submit a pull request adding the relevant information to the `plugins.json` of [powder-plugins](https://github.com/jaruba/powder-plugins).

Example of a correct `plugins.json` [can be seen here](https://github.com/jaruba/powder-plugins/blob/gh-pages/demo-plugins.json).

Description of all required fields:

```
{
    "repo": "my-cool-plugin", // repo name as it is shown on github
    "author": "jaruba", // author name as it is shown on github
    "title": "My Cool Plugin", // plugin title
    "version": "0.0.1", // latest plugin version
    "appVersion": 0.95, // minimum Powder Player version it works on
    "description": "Does some really cool things!" // plugin description
},
```

The plugin description, although limited to only 1 line, does accept HTML too, so you can create new lines with `<br>` is you want.

Upon acceptence of the PR, your plugin will instantly become available to all Powder Player users around the world.

If you want to update your plugin, just make a new `plugin.zip`, release it with a new tag, and submit another PR to change the `version` tag in `plugins.json`