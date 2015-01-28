> **NOTE:** The examples all use the installation `education`, please replace all instances of `education` with your installation.
>  Also `adspace id's` used here are taken from `education`, so replace them with `adspace id's` from your installation.
 
See [Basic](https://github.com/briandemant/adserving_howto/wiki/Using-adserv.js-(Basic)) for basic usage.

## Load the Skin: 
 
> **What is a skin?** A skin is a banner type, in which both a regular banner (gif / html5 / flash) and a wallpaper is combined.

Every adspace which is to be ignored when a skin is loaded, must have the property `excludeOnWallpaper` set to true. This is not nessesary for wallpaper as it is automatically excluded.

New properties:

* `adspace.excludeOnWallpaper` : set to true on all adspaces to be excluded OR
* `excludeOnWallpaper` : list of adspaceid's to be excluded
* `wallpaperTarget` : set to `css id` of wallpaper if target is *NOT* body
* `originalWallpaper` : set to filename (or partial/full path) or '' (empty string) if the site does not have a default wallpaper

I order to use skin with adserv.js, the adspace must first be loaded synchronously before `AdServ.load` is called.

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

In this example we have a top banner, a plain banner, 2 x vertical banners and a regular wallpaper. We don't want the vertial banners and the regular banners to be loaded if a skin is loaded in the top banner. 

The flow can can be described using the following pseudo code:

```js 
loadTopBannerSynchronously();

if (topbanner.isSkin()){
	loadAsync(plain_banner)
} else {
	loadAsync(plain_banner,vertial_banners,wallpaper);
}
```

### When wallpaper is in body:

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
	      { id : 43, target : 'vertial_banner_left', excludeOnWallpaper: true }, // excluded
	      { id : 31, target : 'vertial_banner_right', excludeOnWallpaper: true }  // excluded
	   ],
	   wallpaper : { id : 78 }
	});
</script>
```
 
### When wallpaper is in a div:

HTML for the page:

```html 
<!doctype html>
<html lang="en">  
<body>
	<div id="wallpaper"> <!-- ==================== wallpaper div -->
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
	</div>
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
	   adspaces : [
	      { id : 11, target : 'plain_banner' },
	      { id : 43, target : 'vertial_banner_left', excludeOnWallpaper: true }, // excluded
	      { id : 31, target : 'vertial_banner_right', excludeOnWallpaper: true }  // excluded
	   ],
	   wallpaperTarget : 'wallpaper',
	   originalWallpaper : '',
	   wallpaper : { id : 78 }
	});
</script>
```
 
### When wallpaper has a default:

HTML for the page:

```html 
<!doctype html>
<html lang="en">  
<body style="background-image: url('/images/wp.png')"> <!-- ======= default wallpaper -->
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
	   adspaces : [
	      { id : 11, target : 'plain_banner' },
	      { id : 43, target : 'vertial_banner_left', excludeOnWallpaper: true }, // excluded
	      { id : 31, target : 'vertial_banner_right', excludeOnWallpaper: true }  // excluded
	   ],
	   originalWallpaper: 'wp.png',
	   wallpaper : { id : 78 }
	});
</script>
```
 
### Alternative way of marking adspaces for exclusion:

HTML same as above and the async code

```html
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
<script type="text/javascript">
  AdServ.load({
       keyword : '',
	   searchword : '', 
	   adspaces : [
	      { id : 11, target : 'plain_banner' },
	      { id : 43, target : 'vertial_banner_left' },  // excluded
	      { id : 31, target : 'vertial_banner_right' }  // excluded
       ],
	   excludeOnWallpaper : [43, 31]
	   originalWallpaper: 'wp.png',
	   wallpaper : { id : 78 }
	});
</script>
```
 