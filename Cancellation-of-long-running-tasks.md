### Cancellation of long running tasks

#### The cancel tasks button.

![cancellation button](https://github.com/alban-read/scheme-web-view/blob/master/assets/cancellation.png)

---
To cancel a task click on the stop button.

This sends a message to tell the application to clear pending functions and messages.

The Window title displays (x.y) where x are the pending functions in the queue; and y are the pending messages.

Cancellation; drains the queues of both tasks and messages and sets the cancellation flag to true; that tells the scheme script to stop.

The reason this function is needed; is because you can not press control+c as you would in a terminal; and you can not press escape as you would do in a win32 app. (You can press them; but they dont get through to the app; I guess the web view eats them.)

---
#### Understanding cancellation.

Cancelling a long running task is a fairly complicated thing to do.

It is not advisable to kill a thread; so instead a cancellation  flag is set.

loop constructs in the scheme scripts are modified to check to see if they should stop looping.

#### This is an example of a long running task; while true never ends...

```Scheme
(while #t
  (web-eval
    "ctx.strokeStyle = 
    '#'+((1<<24)*Math.random()|0).toString(16);")
  (draw-line (random 1000) (random 1000) (random 1000)
    (random 1000) (random 12)))
```
Clearly running forever is a bad thing; and would lock the session up.

---
#### The cancellation message

The web view sends message 1064 to the application; this is set to run the cancellation function (that drains the queues); and sets the cancellation flag.

The stop button sends the message.

```html
      <button class="btn btn-light btn-sm">
                <a href="#"  onclick='cancelmessage();return false;'> 
                <i class="fa fa-stop-circle" aria-hidden="true" style="color: #5c809e"></i>
                </a>
            </button>
```

The cancel function invoked by the button; posts the message to the host app.

```JavaScript

    function cancelmessage() {
        window.chrome.webview.postMessage('::api:1064');
    }

```
When the C++ host application receives the API calls; calls below 64 are sent to scheme.

However the app also checks for the cancel message up at 1064.

```c++

... 
	// `internal` api calls handled here
					switch (n)
					{
					case 1064: // cancel queued tasks
						cancel_commands();
						return S_OK;
						break;
...
				 
```

The api:1064 calls cancel commands

```C++
void cancel_commands()
{
	cancelling = true;
	WaitForSingleObject(g_commands_mutex, INFINITE);
	while (!commands.empty())
	{
		commands.pop_front();
	}
	commands.shrink_to_fit();
	ReleaseMutex(g_commands_mutex);
	WaitForSingleObject(g_messages_mutex, INFINITE);
	while (!messages.empty())
	{
		messages.pop_front();
	}
	messages.shrink_to_fit();
	ReleaseMutex(g_messages_mutex);
	Sleep(250);
 
}
```
This function drains the pending queue of functions; and also the queue of pending messages waiting to be sent to the browser.

It also sets cancelling to true; which is checked by this scheme function.

```Scheme
(define escape-pressed?
  (lambda () ((foreign-procedure "EscapeKeyPressed" () ptr))))
```

That scheme function calls back into the application to check the cancelling status is not true.

```C++
extern "C" __declspec(dllexport) ptr EscapeKeyPressed()
{
	if( cancelling )
	{
		cancelling = false;
		return Strue;
	}
	return Sfalse;
}
```

This check is a part of the standard scheme loops such as while


```Scheme 
(define-syntax while
  (syntax-rules ()
    [(while test body ...)
    (let loop ()
       (if (and (not (escape-pressed?)) test)
           (begin body ... (loop))))]))

```

It is called escape-pressed? because that is what you would normally do; pressing escape has no effect here.

#### What does this mean for scheme scripts?

If functions do run away; and you use the standard loops; you can cancel them with a reasonable chance of success.

When you write your own loop; remember to check _if escape is pressed_; otherwise it could run forever.

In scheme it is normal to use recursion; where a loop is implemented by a tail call; unlike other languages we do not always or even typically use the loop functions. 

Just be mindful that recursive functions always need a termination reason; and you need to consider making a check for cancellation also part of that clause.

Overhead: checking for cancellation on every iteration is an overhead; it is a function call to C++ from scheme.
If you have well bounded brief loops; you do not need to do this check.

Potentially long running loops; are a very good candidate for adding a check.

The only option when cancellation fails; is restarting the application.

### Long running tasks in general

Generally if you are writing an interactive application; long running tasks are not a good idea.

### Plans (not yet implemented)
Consider running background tasks in another process; there is no reason we can not spin up a sub process; and run another instance of the scheme interpreter; to perform some long running task; then add the results from that process to the message queue.



---





