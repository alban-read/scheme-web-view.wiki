### Web View and Native App

## A picture; native (Win32 App) on top of Web View version.

![Web View and Native](https://github.com/alban-read/scheme-web-view/blob/master/assets/WebViewAndNative.png)

The native win32 application mainly written in C++; on top of the equivalent(ish); modern web view version.

The functionality is very similar. 

Drawing random lines is not a great achievement but it is useful for testing update speed.

In the web view; each line (in this case is a being posted as a message for JavaScript to evaluate); in the win32 app; the draw line function is a native call to the GDI+; working on a bitmap; however the bitmap display is only updated with the show command. 

Neither application updates the 'canvas' in anything like real time; they are reasonably equivalent.


