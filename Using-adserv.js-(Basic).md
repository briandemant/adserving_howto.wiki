## Adserving 'append' method howto

> **NOTE:** The examples all use the installation `education`, please replace all instances of `education` with your installation.
>  Also `adspace id's` used here are taken from `education`, so replace them with `adspace id's` from your installation.

## Basic 

* `target` are the `css id`'s which content are replaces with ads
* `keyword` is one of the registered keywords on the adspaces. Adspaces without this keyword will ignore it.
* `searchword` is the search term(s) used on the page. 

`keyword` and `searchword` are optional, and can be left out if they are irrelevant.

### Usage:

Add the ads on your page:

```html 
<div id="target_1"></div>
<div id="other_target"></div>
```

And include the following at the buttom of the page

```html 
<div id="target_1"></div>
<div id="other_target"></div>

<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
<script type="text/javascript">
  AdServ.load({
       keyword : '',
	   searchword : '',
	   adspaces : [
	      { id : 784, target : 'target_1' },
	      { id : 787, target : 'other_target' }
	   ]
	});
</script>
```

### Dynamically:

If your site includes the adspaces dynamically, it can be done by collecting adspaces in an javascript array, like this:

```html
<!--this is the first adspace-->
<div id="target_1"></div>
<script type="text/javascript">
	var myAdspaces = myAdspaces || [];
	myAdspaces.push({id : 784, target : 'target_1'});
</script> 

<!--Some content-->
<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Blanditiis, molestias, non! Consequatur delectus in
   iure minus neque obcaecati praesentium provident quaerat repudiandae ut.</p>

<!--this is the second adspace-->
<div id="other_target"></div>
<script type="text/javascript">
	var myAdspaces = myAdspaces || [];
	myAdspaces.push({id : 787, target : 'other_target' });
</script>
```

and then include the following in the page footer

```html  
<script type="text/javascript" 
         src="http://education.adservinginternational.com/api/v2/js/adserv.js"></script>
<script type="text/javascript">
  AdServ.load({
	   keyword : 'sport',
	   adspaces : myadspaces
	});
</script>
```