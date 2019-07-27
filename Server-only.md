## Server only

A server only version; binds scheme to the web server; it does not include the web browser control.

This is sufficiently different that I have create a new service repo; that contains it.

In this case a small server window opens.

* You then browse to it using your local web browser; which is hopefully a modern version of edge or chrome.

* This is more portable; while the new web view control is not available.

The differences are:-

* Requests from the browser code; use get and/or post web requests.

* The server side communications can only use server side events. 

Although this is not a problem.

![Server only picture; with chrome.](https://github.com/alban-read/scheme-web-view/blob/master/assets/Server.png)

---

The application running without a web view control; useful where the web view control is unavailable.
