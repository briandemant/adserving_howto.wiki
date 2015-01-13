> **NOTE:** The examples all use the installation `education`, please replace all instances of `education` with your installation.
>  Also `adspace id's` used here are taken from `education`, so replace them with `adspace id's` from your installation.
 
See [Basic](https://github.com/briandemant/adserving_howto/wiki/Using-adserv.js-(Basic)) for basic usage.

## Wallpaper: 
  
Rules concerning wallpapers:

* Wallpapers are considered **last** when includes/excludes are calculated.
* Must be an image and cannot be flash or html5

```
 
### When wallpaper is in body:

HTML for the page:

```html 
<!doctype html>
<html lang="en">  
<body>
	<div id="topbanner"></div>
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
	      { id : 133, target : 'topbanner' },
	      { id : 11,  target : 'plain_banner' },
	      { id : 43,  target : 'vertial_banner_left' },
	      { id : 31,  target : 'vertial_banner_right' }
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
		<div id="topbanner"></div>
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
	      { id : 133, target : 'topbanner' },
	      { id : 11,  target : 'plain_banner' },
	      { id : 43,  target : 'vertial_banner_left' },
	      { id : 31,  target : 'vertial_banner_right'
	   ],
	   wallpaperTarget : 'wallpaper',
	   wallpaper : { id : 78 }
	});
</script>
```
  
### When wallpaper is hidden by elements

When the wallpaper is loaded, the class `adserving_wallpaper_loaded` is added to the body dynamically

```html 
... 
<body class='adserving_wallpaper_loaded'>
...
```

This should be used to hide elements that should disappear when a banner is loaded as wallpaper.

An example on how to do this:

```css
/* default wallpaper */ 
body {
	background-image:url('/images/wp.png');
	background-repeat: y-repeat;
}
.menu-extensions {
	background-image:url('/images/menu-extra.png');
	background-repeat: x-repeat;
}

body.adserving_wallpaper_loaded {
	background-repeat: no-repeat;
}

body.adserving_wallpaper_loaded > .menu-extensions{
	display: none;
}
