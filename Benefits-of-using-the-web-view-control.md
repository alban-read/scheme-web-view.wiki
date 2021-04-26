### Benefits and Disadvantages of using the web view control 

## Compared to embedding the application in an entire browser

* Easier to use; simple interface provided by vendor

* Minimal Scheme App is only a few megabytes in size 
( Not 50 (for the whole of chrome); since an O/S provided control is used.)


## Compared to writing a desktop app.

I have written a similar [application](https://github.com/alban-read/Scheme-Windows-Tiled-Shell) as a native desktop C++ application.
- The benefits of using a browser for the user interface seem clear from that experience.
- Firing JavaScript at a canvas is less work; than embedding GDI+ or Direct2D commands into a C++ application.

In the web view; the codemirror editor already knows how to syntax highlight scheme; and match the brackets; in the desktop application the scintilla control had to be told how to do that.

The desktop application is essentially more efficient; there is a huge additional layer of mainly hidden complexity and functionality added when using the web view control; only a tiny fraction of the extra functionality is used; but it is all available via JavaScript.

## Compared to a web server
A key question is: what are the benefits of embedding the web view control in your application; rather than just using a local embedded web server.

There is a sister repo that uses a web server; and a regular browser; so you can compare the two.

The web view control integration is a nicer user experience; but of course it was a preview; and I have to use the straight server approach with older versions of windows 10.


## Are there functional or performance benefits; what are the disadvantages?

### Disadvantages
Clearly if you write your JavaScript to work directly inside the web view control; it no longer functions with any browser, you can not run the app in a standard browser; so that is the feature you lose.

### Performance
Posting messages over a communications channel; might be faster; except that posting them at a high rate; overwhelms the views event queue; so you need to add a delay. The messages need to be throttled. For example by adding sleep statements to scripts.  

Using a local web server; I see a few milliseconds for the network connection; and I have had to add a delay of a few milliseconds to the native communications channel in each direction.

I have added the option to use server side events; in addition to the web view control post message channel; and they _seem better_ when it comes to not blocking the event loop of the web control. This is a _choice_ you can switch between them in the scheme base.ss code.

### Functionality
I think functionality remains the same; API calls implemented using the communications channel; can be equally implemented as conventional web requests.
The Web Exec function might be implemented using eval and normal JavaScript files.

It looks like the Web Exec function is more like loading a script; than it is like running eval inside a script.
And also the Web Exec function does seem to work across threads.

### Code Size and complexity

No real difference I can see between web server only and the web control in complexity.
 


