You do not have to use Ryuzine Writer to author your Ryuzine Reader documents.  You can even repurpose existing documents and convert them to Ryuzine format by tagging the elements in the document with semantic ID attributes and classes.

##The Unique IDs

These elements are actually considered part of the web app presentation and not part of your document itself.  They each use a unique ID because you can only have one of each of these elements:

**splash_title** - the title text, or image, that will appear on the splash screen while the webapp is loading.

**summary** - a short (155 word or less) description of the document’s content.  This should appear near the top of your document in order to be picked up by search engines as the “blurb” for the document in search results (though there is no guarantee any given search engine will actually use it).

**splash_screen** - if you want the splash screen default text replaced with an image (for example you want to put an advertisement on the splash screen) place it inside a container with this ID.

**appbanner** - if you want to utilize the built-in “mobile style” banner advertising feature place the banner ad image inside this box, wrapped inside the link to whatever the ad is promoting.

**applogo** - an optional image, preferably an icon or logo, that will be used on the Ryuzine Reader phone UI navigation bar or the Ryuzine Rack catalog navigation bar (note: Rack catalogs can have their own custom branding which will override this when the catalog is loaded).

**welcome_sign** - in landscape view on tablets or desktops, with the Ryuzine publication closed, this would be the “empty” space on the background to the left of the front cover (or the right of the front cover for right-bound publications).

**exit_sign** - in landscape view on tablets or desktops, with the Ryuzine publication closed, this would be the “empty” space on the background to the right of the back cover (or to the left of the back cover for right-bound publications).

**permalink** - either the main URL of the publisher’s website or the URL of the publication.  This is intended for use by downloadable, archive publications for offline reading, to provide a reference link back to the publisher online.

**copy_right** - optional element into which authors/publishers can place their copyright notice for the publication.  This is also displayed on the Splash Screen when the webapp is loading.

##The Class Names

For publication elements that are not unique their containers are tagged with a specific class name indicating what kind of element they are.  The classes in parentheses below are the ones used by the OLD document specification, but are still valid for backwards compatibility reasons and converting documents created with the beta versions to the current format (future releases will likely drop this backwards compatibility, so you should use only the new format class names).

**page** - a container defining a discreet virtual page.  Pages must appear in the document code in the order they should appear in the final Ryuzine publication.  Within Ryuzine Writer the additional "recto" (right hand) and "verso" (left hand) alternating classes are added to position pages when viewing as two-page spreads in the editor.  Outside of Ryuzine Writer, however, "recto" and "verso" are not required.

**header (_section_head_)** - the title for a specific page.  This should be nested inside its corresponding “_page_” container and you should have the same number of headers as pages.

**live (_page_box_)** - this is the actual container for the page content text and images.  It should be nested inside the corresponding “_page_” container and after the “_header_” for that page.

##The Sections

Ideally the elements above should be organized into three separate sections, which will make them more compatible with being imported into Ryuzine Writer.  The three sections are defined by the following ID attributes:

**front_matter** - intended to contain the _splash_title, summary, splash_screen, appbanner, applogo,_ and _welcome_sign_

**issue** - intended to contain all the document’s _page_ containers.

**end_matter** - intended to contain any embedded _lightboxed_ content, _exit_sign, permalink,_ and _copy_right_ elements.

This organization in Ryuzine Writer allows you to toggle the visibility of the non-document elements, which would appear before and after the actual document pages.  Technically, however, you can place whichever unique elements you like in either the _front_matter_ or _end_matter_ sections, however the suggested order will allow your document to maintain a logical reading order even when the Ryuzine webapp script is not applied to it.

##Embedded Lightbox Content

The embedded lightbox system has it’s own ID and class name attributes:

**issue_gallery** - the ID for an (optional) container for embedded lightboxed content.

**light_boxed** - the class name for a generic embedded lightbox container, which ideally should be inside the _issue_gallery_ container.

**caption** - the class name for a generic embedded lightbox containers (optional) caption text.  This should be nested inside of the corresponding _light_boxed_ container with whatever content it is captioning.

The embedded lightbox functions have been moved into two new add-ons.  The one based on the old, built-in method is called simply “**lightbox**” and it _requires_ all content be embedded in the document.  The newer method in the “**ryulightbox**” add-on works with both embedded content and direct links to media (which doesn’t require embedding the content in the document).  The “_issue_gallery_” element, if used, should be nested inside of the “_end_matter_” container.

While the Ryuzine webapps don’t care what type of HTML element you use as a container it is strongly recommended that the “_light_boxed_” container be a `<figure>` and the “_caption_” container be a `<figcaption>` inside of it.

###Opening Lightboxed Content

Whether you are using the original “lightbox” add-on or the new “ryulightbox” add-on the method of invoking the lightbox from a link/thumbnail is the same.  Simply add to the link: _rel=“lightbox”_

See the README inside whichever lightbox add-on you are using for details on how to set other aspects of how the lightboxed content will be displayed, such as the content orientation or caption text.

## Document Properties

Some document properties are pulled from the elements in the `<body>` of the document, others are pulled from `<meta>` tags in the `<head>` of the document:

`<meta name = “author” content=“Jane Doe”/>`

`<meta name=“keywords” content=“comma, separated, list, of, keywords”/>`

`<meta name=“generator” content=“Ryuzine 1.0”/>`

The “_generator_” meta tag simply helps Ryuzine Writer know what document specification the publication is supposedly using.
