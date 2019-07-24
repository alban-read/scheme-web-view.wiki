### Benefits and Disadvantages of using the web view control 

## Compared to embedding entire browser

* Easier to use; simple interface provided by vendor

* Minimal Scheme App is only a few megabytes in size; not 50; since O/S control is used.


## Compared to writing a desktop app.
I have written an extremely similar application previously as a desktop C++ application.
The benefits of using a browser for the user interface seem clear from that experience.
Firing JavaScript at a canvas is less work; than embedding GDI+ commands into a C++ application; to get the same effect.

## Compared to a web server
A key question is: what are the benefits of embedding the web view control in your application; rather than just using a local embedded web server.

Are there functional or performance benefits; what are the disadvantages.

### Disadvantages
Clearly if you write your JavaScript to work directly in the web view control; it no longer functions remotely, you can not run the app in a standard browser; so that is a feature you lose.

### Performance
Posting messages over a communications channel; might be faster; except that posting them at a high rate; overwhelms the browser event queue; so you need to add a delay. (It turns out that while web-exec needs a delay; the messages do not need one; so they really are faster.)

Using a local web server; I see a few milliseconds for the network connection; and I have  had to add a delay of a few milliseconds to the communications channel.

None the less; the application still feels more responsive with the event listener than it did with the web requests; hard to measure but the individual requests round trip latency is probably a lot lower; even if the request rate is not higher.

### Functionality
I think functionality remains exactly the same; API calls implemented using the communications channel; can be equally implemented as conventional web requests.
The Web Exec function might be implemented using eval. 

It looks like the Web Exec function is more like loading a script; than running eval inside a script.
And also the Web Exec function does seem to work across threads.

### Code Size and complexity
No real difference I can see between a web server and a web control.

I will explore this further.



