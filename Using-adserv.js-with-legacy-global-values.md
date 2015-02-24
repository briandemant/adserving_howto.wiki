> **NOTE:** The examples all use the installation `education`, please replace all instances of `education` with your installation.
>  Also `adspace id's` used here are taken from `education`, so replace them with `adspace id's` from your installation.
<div style='color:red'>
## NOTE

Do not use global variables when starting from scratch .. see [basic](Using-adserv.js-(Basic))
</div>
## Global variables 

When migrating from old global variables the following method can be used.

### Usage:

The traditional way to put ads on your page:

```html 
<div class="ad" id="ad_target">
<script type="text/javascript">
	if(!window.ba_adspaces)
		window.ba_adspaces=[];
	window.ba_adspaces.push({'id':220,'target':'ad_target','keyword':'forside','searchword':searchwords,'context':'menubanner'});
</script>
</div>
```

And include the following at the buttom of the page

```html  
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
<script type="text/javascript">
  AdServ.load(); // <- will now load using the global variables ba_adspaces and ba_wallpaper
</script>
```