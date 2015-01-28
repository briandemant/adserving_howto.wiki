> **NOTE:** The examples all use the installation `education`, please replace all instances of `education` with your installation.
>  Also `adspace id's` used here are taken from `education`, so replace them with `adspace id's` from your installation.
 
See [Basic](https://github.com/briandemant/adserving_howto/wiki/Using-adserv.js-(Basic)) for basic usage.

## Combining adserv.js with synchronous loaded adspaces:  

Synchronously js code (Used in all examples below):

```html 
<div id="topbanner">
	<!-- Synchronously js code: -->
	<script type="text/javascript">
		var adspaceid = 6;
		var keyword = '';
		var adServingLoad = adServingLoad || '';
		document.write('<scr'+'ipt src="http://education.adservinginternational.com/js.php?'
			+'adspaceid=' + adspaceid + '&keywords=' + keyword + '&sw=' + searchwords 
			+'&adServingLoad=' + adServingLoad + '&rnd=' + Math.random() +'"></scr'+'ipt>');
	</script>
</div>
```
 
## Load the rest of the banners:
 
HTML for the page:

```html 
<!doctype html>
<html lang="en">  
<body>
	<div id="topbanner">
	<!-- Synchronously js code here -->
	</div>
	<div id="vertial_banner_left"></div>
	<div id="content">
		<h1>The page title</h1>
		<div id="plain_banner"></div>
		<p>The page content</p>
	</div>
	<div id="vertial_banner_right"></div>
	<!-- Async js code here -->
</body>
</html>
```

And the async code

```html
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
<script type="text/javascript">
  AdServ.load({
       keyword : '',
	   searchword : '',
	   originalWallpaper : '',
	   adspaces : [
	      { id : 11, target : 'plain_banner' },
	      { id : 43, target : 'vertial_banner_left' },  
	      { id : 31, target : 'vertial_banner_right' }   
	   ],
	   wallpaper : { id : 78 }
	});
</script>
```
   