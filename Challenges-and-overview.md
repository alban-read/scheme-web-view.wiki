### Challenges

#### There are a few; that sort of means there are also - lots of opportunities.

The three main components are the hosting C++ application; the scheme engine that it hosts; and the web view control that it hosts.

The host application opens a communications channel between the web view and the scheme engine.  There is also a local loop web server in the hosting application; to get the web view control up and running; feed it content; send it messages.

There is code for the UI written in JavaScript and HTML; there is the unmodified binary scheme engine; and the small C++ host application.

#### Threading

Our computers often have many CPUs and it is a good thing to be able to use them to complete work faster.

Firstly here are the main threads that are always running.

* A thread that runs the user interface including the interface to the web view control.
* A thread that evaluates scheme expressions.
* A thread that runs a web server; and sends messages to the browser from a message queue.
* A thread that collects garbage; and tidies up message and command queues.
* A thread that displays status.

All of these threads do some work; which does mean that the overall program can use several CPUs assuming it is doing something active.  On idle it is very idle indeed.

The integrated scheme engine only runs in one thread at a time; potentially in a different background thread to the web view control and the web server.

The web view will only update itself; if we speak to it nicely from the UI thread; (a lot like the rest of the Windows GUI).
The scheme engine assumes it may be on another thread to the UI; and posts messages back.
The single threaded version of scheme is used; only one thread is active in scheme at any time; under many circumstances calls to scheme will queue up in the background.  
The order of completion of processes is typically important.

I can not get multi-threaded scheme to work at all yet.

Simply swapping single threaded scheme for multi-threaded in this app causes a vast number of crashes; even if everything between the host and scheme is wrapped in activate and deactivate thread calls. 

It is not clear to me that running multi-threaded scheme _will bring many benefits_; we still need to preserve the order of events; it might be useful for running background tasks; although these could be also implemented as separate processes; which might be a lot less risky; even if it is a primitive approach to take.

### Calling into scheme 

Scheme foreign callable; is a call by function pointer mechanism; again I am having trouble getting that to work at all; following the pattern of :- locking the scheme objects; sending the address to the host and having the host call it back; _tends to result in a fatal crash_; so for the moment; the calls to scheme are made by name; not by function pointer; and the values passed in have to be scheme objects; not strings.


### concurrency and parallelism

There is asynchronous messaging and event loop concurrency at play.

There is some parallelism (using many CPUs); as scheme engine and web view; are in different threads; and both can work on the same problem.

It is interesting that the web control can spin up multiple windows; that may even (not sure) run in separate processes.  

On the web side there is such a thing as web workers that could be used; to run long running tasks in parallel in the web view.

#### The Web server

The web server has been saving the day here; it still seems like _it should not be necessary_ to have a web server with an integrated web view control; exploring ways to replace it will web view functions will be interesting.

Meanwhile it is very, very useful; so perhaps it does remain.

#### Textual messages

The communications between the hosting application and the control appears to be mainly textual. Which is a reasonable starting point. You get a chance of simple text; or JSON; as in simple text in JSON format; there is no way to send binary data in a message. 
 
As an example; we send JavaScript text from the host to the web view control for it to evaluate and execute.

I am not seeing an interface that allows us to call a function in the web view control; while providing parameters; it seems we are talking to the browser at the moment; but not to the V8 JavaScript engine in the browser directly. There may be a way of doing this; I have not read about yet.

The older browser control based on IE8..11 did allow a function to be called in the browser; did allow parameters to be more than strings.

#### Many Languages

- You end up with at least three; there is scheme; which I obviously like as an interactive; yet still efficiently and responsively compiled script language;  there is C++;  and JavaScript+HTML+CSS.
- All of these are going to be involved; and you may wonder how useful each is and what role it might have.
- The scheme engine (apart from being embedded in the C++ host); can itself embed C++ libraries.
- So it can be used to glue a lot of useful libraries together in a composable way; and unlike C++ scheme is very interactive.
- Having the web view as a kind of super advanced user interface (I mean here the whole browser not this little app) is very nice; it is very malleable.
- The fact that the web view also contains its own very fast compiled language is also interesting.



### Strings and text

In C++ strings are a general pain; each significant C++ library;  reinvents something; all of them are very similar.   The std:: library is always being extended or sidestepped and replaced.

What would be nice (and which we do not seem to have) would be a fictional universal 32bit element indexable and mutable string (an array of code points);  with a compressed representation for interchange. 

### Back to reality.

- Unicode needs over 20 bits to encode the code points for the whole worlds character set.
- The western world started out with a 7 bit US specific standard.
- UTF8 extends that with a variable length encoding with code points taking up various numbers of bits; this is almost like; or perhaps it literally is; a kind of text compression format.
- Later there was a 16 bit encoding; that is still not large enough; and that was followed by variable length 16 bit encodings. So ended up being not indexable again.

The three different technologies here are probably using different string formats.

Scheme strings are simplest; they have a large single element per code point.

When Scheme talks to foreign functions it seems to want to use UTF8 for interchange.

Meanwhile windows and the browser control and JavaScript are using 16bit string formats; potentially these are different 16 bit string formats; where either a single or multiple elements represent a code point.

So translation is required between Scheme; Windows; and the Web View control.

Getting that correct will probably be more work; than just getting it working has been.

Above and beyond the strings there are no doubt other issues with character sets that require a great deal of thought and attention; it may become more interesting when the database and excel components are glued in.

### Accessibility

The browser control *presumably* has all the necessary technology features for that.

As an example the browser control can also read the text out.

The views are all zoomable; which is helpful if you need larger text; CSS styling is flexible.

Technology is not sufficient; this is also an area of expertise knowledge and skill.


