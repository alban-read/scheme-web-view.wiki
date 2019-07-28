### A scheme web view

#### The evaluate function

In scheme an elevator evaluates the functions from the pane and returns the results as text.

This is the essence of the entire application; so it is nice that it is straightforward.

```Scheme
(define eval->string
  (lambda (x)
    (define os (open-output-string))
    (try (begin
          (set! expressions x)
           (let* ([is (open-input-string x)])
             (let ([expr (read is)])
               (while
                 (not (eq? #!eof expr))
                 (try (begin (write (eval expr) os) (gc))
                      (catch
                        (lambda (c)
                          (println
                            (call-with-string-output-port
                              (lambda (p) 
                                (display-condition c p)))))))
                 (newline os)
                 (set! expr (read is)))))
           (get-output-string os))
         (catch
           (lambda (c)
             (println
               (call-with-string-output-port
                 (lambda (p) (display-condition c p)))))))))
```

In the web page the JavaScript sends an evaluate message.

```JavaScript
    function evaluateselectedexpression() {
        var text = expression_editor.getSelection();
        window.chrome.webview.postMessage('::eval:' + text);
        localStorage.setItem("lastExpression", text);
    }
```

When shift control is pressed this is called.

The message ::eval: and the text is posted; very like an API call (see api calls.)

In the host C++ application a handler is invoked by the web view control.

```C++
const char* eval_cmd = "::eval:";
if (text.rfind(eval_cmd, 0) == 0) {

 // we are going to try and evaluate the message from the browser.
    const auto scheme_string = CALL1("eval->string", 
                                   Sstring(text.c_str()+strlen(eval_cmd)));
    std::string result;
    if (scheme_string != Snil && Sstringp(scheme_string))
    {
        result = Assoc::Sstring_to_charptr(scheme_string);
    }
    std::wstring response;
    if (result.rfind("::", 0) == std::string::npos)
        response = L"::eval_reply:";
    response += s2_ws(result);
    webview->PostWebMessageAsString(response.c_str());
    return S_OK;
}
```

The text from the web view; is sent on to scheme; and the reply from scheme is sent back to the web view.

The web view has an event handler that watches for the eval_reply response.



```JavaScript
// evaluator
var eval_reply = "::eval_reply:";
if (text.indexOf(eval_reply) !== -1) {
    console.log("eval reply", event);
    result_editor.setValue(text.slice(eval_reply.length));
    gettranscript();
}
```

All it needs to do is display the result.

-----
On the scheme side we can use the web-message function to make the response separate from the request.

This improves interactivity; and is more important when we have scheme evaluating expressions off the UI thread.

Assume web-message exists this becomes:-

```Scheme
;; eval and post back result.
(define eval->string-post-back 
 (lambda (x) 
   (web-message (string-append "::eval_reply:" (eval->string x)))))
```

Evaluate and post back results.

Now the browser need not wait for the results; they will arrive some time in the future.

------

Notes:

Although the request and response have been tightly bound in this example like a regular function call; they don't need to be. __As long as the order of requests and responses is preserved__ they can be separated.

A response to a request can be sent later; this improves interactivity by freeing up the web view to process events rather than making it wait for the scheme engine.

Sometimes the scheme side can spin off longer running tasks; imagine perhaps a database request.

It makes sense to run the engine a separate thread; and to post messages back asynchronously.







