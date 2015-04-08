## Simple Custom CSS Plugin

Go to **Appearance** > **Custom CSS** to make changes. 

This plugin is the absolute easiest & fastest way to make a change. It doesn't require any special server access, and will override any theme css.  

Note: while fast & easy, styles in this section are **less stable** than changes made in the actual **Theme CSS**. The styles entered into this plugin don't get archived the same way, and one day the Simple Custom CSS plugin may no longer be supported, so don;t rely on it too heavily. It's best used to emergency patches, or for trying things out. Eventually, you'll want to add these styles to the main Theme CSS. 

## Theme CSS

Within the theme folder, you'll see a file called style.css. You can add any css you like to this document, but don't alter or delete the commented section at the top. That's required for wordpress to identify and register the theme.

At the time of launch, you'll notice that this file is empty. The main styles for the site are distributed across a number of files, and then compiled using SASS. You can see more about how all that works in [[Advanced Customizations with SASS]]. 
