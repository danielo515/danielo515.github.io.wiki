Welcome to the danielo515.github.io wiki!

Sorry for messing up your wiki. 
But I've been trying to contact you for your double click to edit tiddlywiki plugin.
you can simply do below to change double click support to triple click
> parent.addEventListener(\"click\",function(event){ if (event.detail === 3) self.editTiddler.call(self,event)});\n};
You can even make it configurable. 