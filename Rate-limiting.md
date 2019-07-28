## Scheme Web View

### Rate Limiting

Normally a browser is talking to a remote server; there is some latency to be expected.

Typically a browser handles many requests; but not for example 10,000 in a short period of time.

Typically a browser does complete some significant work; per request.

Generally I find when working with browser technology do not go against the flow.

For faster performance; make each request do more work; remember that the web view is programmable.

---


This web view control is typically talking to another thread in the same program.

The latency is non existent; the web control needs time to do things; like redraw the display.

Hammering the web control with messages; using any mechanism; deprives it of time to process its own updates; the symptoms are that the control whites out; stops responding and essentially; to all intents and purposes crashes and becomes unrecoverable and unusable; _that is not a good user experience_.

To counter that; some rate limiting needs to be introduced.

In the C++ code there are various places; where a delay that keeps the event loop active; is deliberately introduced.

I do not want to slow the application down; I am only doing this to stop it dying; I want the message rate to be as high as possible.

Using a queue approach is probably better; so any necessary rate limiting may use queues more in future.

----
## In scripts

```Scheme
(dotimes
  10
  (sleep 25)
  (dotimes
    100
    (web-eval
      "ctx.strokeStyle = '#'+((1<<24)*Math.random()|0).toString(16);")
    (draw-line (random 1000) (random 1000) (random 1000)
      (random 1000) (random 12))))
```
The sleep function; lets the scheme code; also adjust the time given to the event loop; between calls.

It never occurred to me before than another thread; _can pump a different threads event loop_.

It is unclear if that is a good idea; it reminds me of doidle in VB6.

I have found that using web server; server side events; is better.
Having the web view subscribe to an event stream; and sending messages down that; has kept the view responsive while allowing messages to be sent very quickly.



