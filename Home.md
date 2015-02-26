Welcome to the documentation on how to intetrage your site with [fmAdserving](http://www.fmadserving.dk/)


### adserv.js

* [Basic Usage](Using-adserv.js-(Basic))
* [Using Skin Banners](Using-adserv.js-with-skin)
* [Group by context](Using-adserv.js-with-context)
* [With wallpaper](Using-adserv.js-with-wallpaper)
* [With synchronous loaded adspaces](Using-adserv.js-with-synchronous-loaded-adspaces)
* [legacy global variables (ba_adspaces)](Using-adserv.js-with-legacy-global-values)

### responsive.js
 
see documentation for adserv.js BUT in all examples change the script from 
 
adserv.js
```html
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
```

to  

responsive.js
```html
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/responsive.js"></script>
```

## Differences
The reponsive version all target elements which are either "display:none", "opacity:0" or "visibility:hidden" are **NOT** loaded and therefore not countet. But will be later, if/when they later are made visible