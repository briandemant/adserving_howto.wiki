> **NOTE:** The examples all use the installation `education`, please replace all instances of `education` with your installation.
>  Also `adspace id's` used here are taken from `education`, so replace them with `adspace id's` from your installation.
 
See [Basic](https://github.com/briandemant/adserving_howto/wiki/Using-adserv.js-(Basic)) for basic usage.

## Context (grouping of two or more banners): 
  
Sometimes you want to use includes/excludes more than once on a page. 

Example: You want topbanner + wallpaper to work together, and then have 2 followbanners and a big centerbanner be from the same campaign.
  
**NOTE:**

* If no context is provided then `__GLOBAL__` is used as default.
* *First* banner in a group must be part of the include/exclude chains.
* include/exclude chains *cannot* span 2 groups.
* if any banner are loaded synchronously the adServingLoad is inherrited 
  by `__GLOBAL__` and **WILL** be used in include/exclude chains.
* Consecutive calls to AdServ.load **cannot** share context.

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
		<div id="big_banner"></div>
	</div>
	<div id="vertial_banner_right"></div>
	<!-- Async js code here -->
</body>
</html>
```

Here we load the following groups:

* `main` : topbanner and wallpaper
* `__GLOBAL__` : vertial_banner_left, vertial_banner_right, big_banner and plain_banner

And because topbanner and  vertial_banner_left are *first* in their group they must be part of the include/exclude chains.
 
```html
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
<script type="text/javascript">
  AdServ.load({
       keyword : '',
	   searchword : '',
	   adspaces : [
	      { id : 133, target : 'topbanner', context: 'main' },
	      { id : 43,  target : 'vertial_banner_left' },
	      { id : 31,  target : 'vertial_banner_right' },
	      { id : 44,  target : 'big_banner' },
	      { id : 11,  target : 'plain_banner' }
	   ],
	   wallpaper : { id : 78, context: 'main', context: 'main' }
	});
</script>
```
 