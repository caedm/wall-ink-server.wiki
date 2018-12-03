This article is meant as a "cheat sheet" to quickly get a new plugin up and running.  This example modifies the "simple_text" plugin to display the latest xkcd comic using the xkcd api.  This exercise was completed in under an hour by copying and pasting code, and writing about 10 lines of new code.

## Copy existing plugin and rename a few things inside the new xkcd.php plugin
1. This plugin started by simply copying the simple_text plugin.
``` cp simple_text.php xkcd.php```

1. At the top of the new xkcd.php file, rename the class from "simpleTextPlugin" to the name of the new plugin, which in this case is going to be "xkcdPlugin.php".  The new line should appear as ```class xkcdPlugin implements iPlugin() {```

1.  Now the plugin needs a unique "plugin" index in the public function "getIndex".  The number 5 has not been used yet, so we are going to replace ```return 4``` with ```return 5```.

1.  Our new plugin needs a relevant name returned by the getName function.  Edit the getName function to ```return xkcd``` instead of ```return Static Images```.

1. Change the isActive function to include a new config parameter that will live in the settings.cfg file.  In this case, we will rename ```simpleTextPluginActive``` to ```xkcdPluginActive```.  We will add the "xkcdPluginActive parameter to settings.cfg file in a later step.

1.  The getResources function needs to return a list of the resource options that this plugin will have.  This plugin will have two options, "Today's Comic" and a "Random Comic".  We remove all code from the existing getResources plugin and add the following lines:

```
//include list of resources.  
//This plugin will only have two staticly defined resources
$xkcdOptions = array("1"=>"Today's Comic","2"=>"Random Comic");
return $xkcdOptions;
```

