## Server only

The server only version; binds scheme to the web server; but does not include the web browser control.

In this case a small server window opens.

* You then browse to it using your local web browser; which is hopefully a modern edge or chrome.

* This is more portable; while the new web view control is not available.

The differences are:-

* Requests from the browser code; use get and/or post web requests.

* The server side communications can only use server side events. 

Although this is not a problem.

![Server only picture; with chrome.](https://github.com/alban-read/scheme-web-view/blob/master/assets/Server.png)

---

The application running without a web view control; useful for remote operation; or where the web view control is unavailable.
