The image viewer is designed around 

* design for accessibility
* design for responsive presentation
* remember that we're displaying *newspapers*

Designing for accessibility meant:

* scroll-to-zoom should be disabled
* controls should have *visible* labels (goodbye offscreen labels!)
* can we avoid treating plain-text as a separate-thing-to-visit?

Designing for responsive presentation meant:

* analytics on other properties tells us the typical user is browsing landscape on laptops

We're displaying newspapers:

* the typical image viewer behavior is to open to fill the **window**
* ...which either provides the full image, small
* ...or the image filling the width of the viewer, requiring the user to *scroll*
* ...and we have top and bottom toolbars, which further take up real estate on the viewer

----

What decisions did we make?

The **image and plain text** are stacked together on the page. Controls let the user quickly navigate to the appropriate area. Text is readily available for screen readers. (This does lead to *very long pages*, if you really want to scroll to the footer.)

Based on user interviews, we decided **prioritize having *readable* images** when pages were opened. After fetching the IIIF metadata for the page image, the [page scripts](https://github.com/mlibrary/fishrappr/blob/master/app/assets/javascripts/page_image_viewer.js) use the current width of the image viewer (based on the current window and styles) and then fixes a height based on the page image metadata. The image viewer is now *taller* than the browser window, and the user can use normal document scrolling to scroll the image.

The viewer has toolbars ([top](https://github.com/mlibrary/fishrappr/blob/master/app/views/catalog/_image_viewer_toolbar_top.erb) / [bottom](https://github.com/mlibrary/fishrappr/blob/master/app/views/catalog/_image_viewer_toolbar_bottom.html.erb)) with visible labels. Much twisty CSS and javascript keeps the toolbars in view as long as appropriate.

Some hoops are jumped through with the page/download options. Twisty CSS/javascript keeps the sidebar in view as the user scrolls the image (to keep the download options available). The sidebar slides under the image viewer at certain breakpoints.

