Below is the same document shown in the [Sample Source Document Code](https://github.com/ryumaru/ryuzine/wiki/Sample-Source-Document-Code) section, only this one has all of the webapp code in the `<head>` tag and other modifications done by **Ryuzine Writer**.  It is shown here if, for some reason, you want to code Ryuzine format documents manually or if you intend to use some other method to author them.

```html
<!DOCTYPE html>
<html>
<head>
	<meta content="text/html; charset=UTF-8" http-equiv="content-type">
	<meta name="apple-mobile-web-app-capable" content="yes" />
	<meta name="msapplication-TileColor" content="#ADDEFA" />
	<meta name="msapplication-TileImage" content="ryuzine/images/app/icons/ryuzine-tile.png" />
	<meta name=“author” content=“Jane Doe”/>
	<meta name=“keywords” content=“sample, document, ryuzine”/>
	<meta name=“generator” content=“Ryuzine 1.0”/>
	<link rel="shortcut icon" type="images/vnd.microsoft.icon" href="ryuzine/images/app/icons/favicon.ico" sizes="16x16 32x32 48x48 64x64 128x128" />
	<link rel="icon" type="image/png" href="ryuzine/images/app/icons/ryuzine-favicon.png" />
	<link rel="apple-touch-icon-precomposed" sizes="114x114" href="ryuzine/images/app/icons/ryuzine-icon-01.png" />
	<link rel="apple-touch-icon-precomposed" sizes="72x72" href="ryuzine/images/app/icons/ryuzine-icon-02.png" />
	<link rel="apple-touch-icon-precomposed" href="ryuzine/images/app/icons/ryuzine-icon-03.png" />
	<link rel="stylesheet" type="text/css" href="ryuzine/css/ui.css" id="ui_format" />
	<!—// change the “dark” to any other available theme to change default appearance //—>
	<link rel="stylesheet" type="text/css" href="ryuzine/theme/dark/theme.css" id="ui_theme" />
	<link rel="stylesheet" type="text/css" href="ryuzine/css/ryuzine_leftbound.css" id="screen_format" />
	<!—// change the href in the next line to your custom stylesheet //—>
	<link rel="stylesheet" type="text/css" href="css/thisissue.css" id="this_issue" />
	<link rel="stylesheet" type="text/css" href="ryuzine/css/blank.css" id="colortext" />
	<title>My Magazine</title>
	<script type="text/javascript" src="js/ryuzine.config.js" ></script>
	<script type="text/javascript" src="ryuzine/js/ryuzine.js" ></script>
</head>
<body id=“ryuzinereader”>
<a href=“#nav” id=“skip2nav”>Skip to Navigation</a>
<div id=“ryu_mask”>
	<div id=“front_matter”>
		<h1 id=“splash_title>My Magazine</h1>
		<p id=“summary”>This is a sample document to show the format for the Ryuzine Document Specification version 1.0</p>
		<div id=“splash_screen”><!- -// empty because I’m not placing a splash ad //—></div>
		<div id=“appbanner”>
			<a href=“link_to_advertiser” target=“_blank”>
				<img src=“images/mybanner.jpg” height=“60” width=“468”/>
			</a>
		</div>
		<div id=“applogo”><img src=“images/mylogo.png”/></div>
		<div id=“welcome_sign”>
			<h2>Welcome!</h2>
			<p>This is my sample document, enjoy!</p>
		</div>
	</div><!—// end of front_matter container //—>

	<div id=“issue”>
		<div class=“page recto” id=“page0”>
			<h2 class=“header”>Front Cover</h2>
			<div class=“live”>
				<p>…whatever is on the cover…</p>
			</div>
		</div>
	
		<div class=“page verso” id=“page1”>
			<h2 class=“header”>Page One</h2>
			<div class=“live”>
				<p>…content on page one…</p>
				<p>Example “lightbox” or “ryulightbox” embedded lightbox links:</p>
				<a href=“#detail0” rel=“lightbox” class=“lb_magnify”>
					<img src=“images/detail0_thumbnail.jpg”>
				</a>
				<a href=“#detail1” rel=“lightbox” class=“lb_photo”>
					<img src=“images/detail1_thumbnail.jpg”>
				</a>
			</div>
		</div>

		<div class=“page recto” id=“page2”>
			<h2 class=“header”>Page Two</h2>
			<div class=“live”>
				<p>Content on Page two</p>
				<p>Example “ryulightbox” direct media link:</p>
				<a href=“images/detail3.jpg” rel=“lightbox” class=“lb_enlarge” data-caption=“Detail 3 Image”>
					<img src=“images/detail3_thumbnail.jpg”>
				</a>
			</div>
		</div>
	
		<div class=“page verso” id=“page3”>
			<h2 class=“header”>Back Cover</h2>
			<div class=“live”>
				<p>…content on the back cover…</p>
			</div>
		</div>
	</div><!—/// end of issue container //—>

	<div id=“end_matter”>
		<div id=“issue_gallery”>
			<figure id=“boxed0” class=“light_boxed”>
				<img src=“images/detail0.jpg”/>
				<figcaption class=“caption”>Detail of First Image</figcapton>
			</figure>
		
			<figure id=“boxed1” class=“light_boxed”>
				<img src=“images/detail1.jpg”>
				<figcaption class=“caption”>Detail of Second Images</figcaption>
			</figure>
		</div><!—// end of issue_gallery container //—>
	
		<div id=“exit_sign”>
			<h2>Thank You!</h2>
			<p>Please read more of my stuff</p>
		</div>

		<a href=“http://www.mysite.com” id=“permalink”>Visit My Site</a>

		<p id=“copy_right”>Copyright 2015 Jan Doe, All Rights Reserved</p>
	</div><!—// end of end_matter container>
</div><!—// end of ryu_mask //—>

<div id="splash">
	<div id="splashcell">
		<div id="splashblock">
			<div style="background:transparent url('ryuzine/images/app/icons/ryuzine-icon-02.png') 0 0 no-repeat;height:72px;width:72px;margin:0 auto;-webkit-border-radius:8px;-moz-border-radius:8px;-o-border-radius:8px;-ms-border-radius:8px;border-radius:8px;-webkit-box-shadow:0px 0px 1000px #fff;-moz-box-shadow:0px 0px 1000px #fff;box-shadow:0px 0px 1000px #fff;">
				<p style="display:none;">This page was made for the <img src="ryuzine/images/app/icons/ryuzine-icon-02.png" alt="Ryuzine Icon" height="16" width="16" align="bottom"> <a href="http://www.ryumaru.com/products/ryuzine/" target="_blank">Ryuzine™ webapp</a>.</p>
			</div>
			<p><noscript style="display:block;margin:0 20px;text-align:left;">App Error: Javascript is disabled! Enable both Javascript and Stylesheets to view as a webapp, or disable both to view as a plain page, then reload/refresh.</noscript></p>
		</div>
		<p id="copyright" class="splash-fineprint">Ryuzine and the Ryuzine logos are trademarks of K.M. Hansen &amp; Ryu Maru</p>
	</div>
</div>
</body>
</html>
```

The `<body>` tag should have the _id=“ryuzinereader”_ which is used add-on API to determine the environment for webapp dependency and what UI elements are present.

The “_ryu_mask_” element is simply a container set to _display=“none”_ to prevent readers from seeing the un-rendered document before the Ryuzine script has reformatted it.

The default “_splash_” element appears at the end of the document so that natural z-indexing will place it atop all the other content.  After the Ryuzine script has reformatted the document, swapping out customizations to the Splash Screen, this element ends up at the front of the rendered document.