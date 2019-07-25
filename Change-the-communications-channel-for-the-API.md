### You can select one of the two communications channels for the API calls

```Scheme
;; use web server server side events
(define web-message web-message-event)
;; use post message
(define web-message web-message-channel)
```

The first uses server side events.

The second uses the web controls postmessage channel.

The web server events seem less likely to block the browser and kill it; and so are less throttled; therefore much faster.


