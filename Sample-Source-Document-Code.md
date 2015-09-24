The code below shows a “source” document in the format created by Ryuzine Writer for "_wip_" (work-in-progress) files.  If you don’t plan to “Build” it in Ryuzine Writer into the Ryuzine Reader webapp you’ll need to manually do some of what Ryuzine Writer does (see [Sample Webapp Document Code](https://github.com/ryumaru/ryuzine/wiki/Sample-Webapp-Document-Code)).

```html
<!DOCTYPE html>
<html>
<head>
	<title>My Magazine</title>
	<meta name=“author” content=“Jane Doe”/>
	<meta name=“keywords” content=“sample, document, ryuzine”/>
	<meta name=“generator” content=“Ryuzine 1.0”/>
</head>
<body>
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
</body>
</html>
```__
