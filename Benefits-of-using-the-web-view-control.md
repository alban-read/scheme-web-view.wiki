### Benefits and Disadvantages of using the web view control 

## Compared to embedding the application in an entire browser

* Easier to use; simple interface provided by vendor

* Minimal Scheme App is only a few megabytes in size 
( Not 50 (for the whole of chrome); since an O/S provided control is used.)


## Compared to writing a desktop app.

I have written an extremely similar application previously as a desktop C++ application.
The benefits of using a browser for the user interface seem clear from that experience.
Firing JavaScript at a canvas is less work; than embedding GDI+ commands into a C++ application; to get the same effect.

In the web view; the codemirror editor already knows how to syntax highlight scheme; and match the brackets; in the desktop application scintilla control has to be told to do that.

The desktop application is essentially more efficient; there is a huge additional layer of mainly hidden complexity and functionality added when using the web view control; only a tiny fraction of the extra functionality is used here; but it is all available via JavaScript.

## Compared to a web server
A key question is: what are the benefits of embedding the web view control in your application; rather than just using a local embedded web server.

You can compare the application with and without the web view control the serveronly exe file; just runs the web server.
You have to use a browser to navigate to it; and you need to use web browser friendly scripts; so use webeditor.html for example.

Are there functional or performance benefits; what are the disadvantages.

### Disadvantages
Clearly if you write your JavaScript to work directly inside the web view control; it no longer functions remotely, you can not run the app in a standard browser; so that is a feature you lose.

### Performance
Posting messages over a communications channel; might be faster; except that posting them at a high rate; overwhelms the browser event queue; so you need to add a delay. The messages need to be throttled. For example by adding sleep statements to scripts.  

Using a local web server; I see a few milliseconds for the network connection; and I have  had to add a delay of a few milliseconds to the communications channel in each direction.

I have added the option to use server side events; in addition to the web view control post message channel; and they seem better when it comes to not blocking the event loop of the web control. This is a choice you can switch between them in the scheme base.ss code.

### Functionality
I think functionality remains exactly the same; API calls implemented using the communications channel; can be equally implemented as conventional web requests.
The Web Exec function might be implemented using eval and normal JavaScript files.

It looks like the Web Exec function is more like loading a script; than running eval inside a script.
And also the Web Exec function does seem to work across threads.

### Code Size and complexity
No real difference I can see between a web server and a web control.

 


