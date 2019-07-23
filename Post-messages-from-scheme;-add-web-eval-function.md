### Posting messages from scheme to web view

There is a communications channel between the host and the web view control.

By exporting a function to scheme we can add a web-message function. 

```Scheme
(define web-message
  (lambda (msg)
    ((foreign-procedure "scheme_post_message" (string) ptr) msg )))
```
This talks to the function in C++ 

```C++
...
Sforeign_symbol("scheme_post_message", static_cast<ptr>(scheme_post_message));
...
ptr scheme_post_message(const char* msg) {
	if (web_view_window == nullptr) return Snil;
	std::wstring wmsg = s2_ws(msg);
	web_view_window->PostWebMessageAsString(wmsg.c_str());
	return Strue;
}

```
Not much work required there; we can now send messages to the event handler that processes API requests.

The first thing to do is add a message to the scheme display function; so things arrive on the display; while 
the function is evaluating and not afterwards.

API call 7 is from scheme to the browser.

```JavaScript
  ...
   // api 7 add text to transcript
        if (text.indexOf(":7:") !== -1) {
            var append_text = text.slice(8);
            transcript_editor.replaceRange(append_text,
                CodeMirror.Pos(transcript_editor.lastLine()));
        }
```

Now the scheme display function can send this message

```Scheme
(define transcript0
  (lambda (x) 
    (web-message (string-append "::api:7:" x))
    (set! transcript (cons x transcript))))
```
The web message has been added to the transcript 0 function; so as well as keeping a transcript in total we send the latest displayed item to the transcript with a message.

The whole transcript is still useful; when the browser changes view; the transcript can be restored.

If you have a function that displays a lot of text; this different behaviour becomes apparent; it seems more interactive.

---
### Adding a web-eval function
Now we have an post message function to send api calls to the JavaScript event handler; the question becomes why not use this to also execute our JavaScript commands.

We have the web-exec function; discussed elsewhere; that function did block the browser event loop; lets add a new function as a message; and see what happens.

In Scheme this is simply another message.

```Scheme
(define web-eval 
  (lambda (script)
    (web-message (string-append "::api:8:" script))))
```
Api 8 was the next number available; which works for evaluate.

This just posts a message to JavaScript with the text to eval.

And in JavaScript all we need to do is literally eval it.

```JavaScript
      // api 8 eval script
        if (text.indexOf(":8:") !== -1) {
            var script_text = text.slice(8);
            eval(script_text);
        }
```
There we are; we have a simulation of the exec script function; Microsoft provides in the web view control.

Testing it.

```Scheme
(define draw-line
  (lambda (x y x1 y1 w)
	(let ([cmd (format (string-append
      "draw_line ( ~s, ~s, ~s, ~s, ~s)")
      x y x1 y1 w)])
      (web-eval cmd ))))
```
To test I just replace web-exec with the new soft coded web-eval.

And remarkably; the slow tree drawing is now fast; while the browser still does not die.
It is odd how it runs; there is a burst of activity; a UI update; a burst of activity and so on; as if the requests are being handled in chunks.

Previously with web-exec; before I added a function to keep the event loop running (which throttles and slows down the requests as a side effect) the web view control would hang and white out; if I sent 1000 draw line instructions.
The web-eval function does not hang; with 1000, 10000 or apparently ever.

So I can conclude that sending messages; and using eval like this is faster and better; as the event handler stays responsive by itself.

I expect it would be possible to simulate the same behaviour in the web exec function; try to throttle every nth request or something like that; or run a timer and throttle every n ms; but why worry; this second approach already works well.

The two functions are slightly different; the browser is waiting for messages; whereas the other function does not need an event handler; and it also triggers a completion callback; you would need to code a message back with this approach.

Interesting.

In any event this is an interactivity improvement all around.
---













