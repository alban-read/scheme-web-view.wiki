### Moving the scheme evaluator to another thread.

At this point the single threaded version of scheme is still used; so we still have only one thing running in scheme at a time; this change moves that scheme evaluation function [only] off the user interface thread.

What makes this possible is that we are now sending messages to the browser asynchronously.

This change makes it possible to send those messages in from another thread; we do this using PostMessage a windows function that sends a message from any thread to a specific window; where it then runs in that windows user interface thread.


The change to scheme post message in C++ adds some indirection.
 
```C++
// post back in; from any thread.
ptr scheme_post_message(const char* msg) {
	if (web_view_window == nullptr) return Snil;
	const std::wstring wmsg = s2_ws(msg);
	PostMessage(main_window, WM_USER + 501, 0,
		reinterpret_cast<LPARAM>(_wcsdup(wmsg.c_str())));
	return Strue;
}
```

This gets handled in the windows message loop
```C++
	// post from another thread	
	case WM_USER + 501: //lparam contains wide message to browser.
	{
		web_view_window->
                  PostWebMessageAsString(reinterpret_cast<wchar_t*>(lParam));
		return 0;
	}

```
So PostWebMessageAsString can now come from any thread.

No change is needed in Scheme or JavaScript.

---
The next change is to update our eval message so that it now starts a new thread.

```C++
        ...
        // may be an eval message..
	const char* eval_cmd = "::eval:";
	if (text.rfind(eval_cmd, 0) == 0) {

	// eval in own thread.
	std::string command = text.c_str() + strlen(eval_cmd);
	eval_text(_strdup(command.c_str()));
	return S_OK;
        }
       ...
```
This now returns immediately as far as the web control events are concerned.

Lastly we need to spin up a thread to run the scheme code.

```C++
// run evaluator on own thread.
DWORD WINAPI  exec_expression(LPVOID cmd)
{
	if (spin(10))
	{
		return 0;
	}

	try {
		std::string scmd = static_cast<char*>(cmd);
		const auto ss = Sstring(scmd.c_str());
		CALL1("eval->string-post-back", ss);
		delete[] static_cast<char*>(cmd);
	}
	catch (...) {

	}
	ReleaseMutex(g_script_mutex);
	return 0;
}


// called when we have the mutex.
void eval_text(const char* cmd)
{
	try {
		auto script_thread = CreateThread(
			nullptr,
			0,
			exec_expression,
			LPVOID(cmd),
			0,
			nullptr);
	}
	catch (...) {
	
	}
}

```
---
This behaves the same as before; however it has the effect that scheme evaluations do not cause delays in the web control; and also makes repeated evaluations form a kind of queue.

It is easy to see the behaviour when you do repeated calls to the slow version of draw tree; the tree is drawn repeatedly while control keeps returning back to the web control; allowing you to invoke the function again.

With multiple threads you need to thing carefully about the lifetime of the command string.














