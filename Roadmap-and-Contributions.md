# Contributing 

You may contribute to the development of this engine in two ways.

**1. Help test, and report bugs or feature requests.**

If there are any needs for your own application or any improvements that you would like to suggest, feel free to open a new issue describing your concern. Testing helps to make this engine robust, stable, and secure. Any feedback or bug reports are greatly appreciated! 

**2. Contribute code & pull requests.**

If you are a developer and would like to suggest a fix, feature, or improvement, feel free to submit your own pull requests to merge changes into the mainline branch! Feature suggestions and improvements are open, and all suggestions will be considered. 

Note that one of the core principles of this engine is to completely reject bloat. Our goal is to develop a highly robust template engine with the _essentials_ needed for powerful template-driven applications. In other words, this engine is lightweight by definition. It is our commitment to keep it small and tidy. Our goal is to avoid the feature creep that has plagued other long-standing options. 

# Long-Term Goals

## Release 1 Roadmap: 

This engine is in beta status. As such, syntax may adjust or change slightly between commits. The major items on the Version 1 todo include:  

* Keep a single file template engine under 10KB
* Implement better error handling/bad input handling. 
* Support dashes in tags, strip malformed input thoroughly. 
* Support JS/CSS escaping. 
* [maybe] Support appending to an existing variable
* [Done] Support blocks/yields

## Version 2 and Beyond (Long Term) 

* Retain a single-file template engine under 25KB
* Offer robust features without software bloat
* Keep syntax consistent, clean, and easy-to-learn

## Features that won't be implemented (for now) 

* Switch statements (complex compiler code required, requires larger footprint. Use if/elseif/else blocks instead) 
* While loops (would require complex logic evaluation within templates in order to set variables/break out of the while loop. Use "for" loops instead.)
* Constants (Set variables in PHP instead) 
* Default (placeholder) values for blocks (Requires complex compiler syntax and significantly increases footprint) 

Although these features are available in some other template engines, they have fundamentally equivalent replacements that are already available in this template engine. Our goal is to keep this engine as lightweight and tidy as possible, so these features will be omitted in the mainline branch for now. A future version may add some of these features at a later date. 

