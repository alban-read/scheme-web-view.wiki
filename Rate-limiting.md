## Scheme Web View

### Rate Limiting

Normally a browser is talking to a remote server; there is some latency to be expected.

The web view control is typically talking to another thread in the same program.

The latency is non existent; the web control needs time to do things; like redraw the display.

Hammering the web control with messages; using any mechanism; deprives it of time to process its own updates; the symptoms are that the control whites out; stops responding and essentially; to all intents and purposes crashes and becomes unrecoverable and unusable; that is not a good user experience.

To counter that; some rate limiting needs to be introduced.
In the C++ code there are various places; where a delay that keeps the event loop active; is deliberately introduced.


