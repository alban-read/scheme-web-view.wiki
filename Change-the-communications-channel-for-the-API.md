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

### The script 

In the JavaScript both these channels are running

```JavaScript
  <script>
        window.chrome.webview.addEventListener('message',
            event => handle_events(event.data));
    </script>

    <script>
        const eventSource = new EventSource('/eventsrc');
        eventSource.onmessage = (e) => {
            data = e.data;
            if (data != "") {
                handle_events(atob(data));
            }
        };
    </script>
```
They both direct events to the same handler function that process the API calls on the web view.











