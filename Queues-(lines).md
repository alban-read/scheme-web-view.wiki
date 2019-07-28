### Queues

Using queues provides two benefits; the first is we have a count of the queue depth that is displayed and tells us how busy the scheme engine is.

The second is that a cancellation function can drain the queues; so operations can be cancelled.


#### Evaluation queue

There is a command queue; when the eval message is sent from the app; the text to evaluate is added to the queue of commands.

If you issue commands; faster than they can complete; this queue will grow larger; this is the first number in brackets in the status displayed in the windows title bar. If it starts getting large; you know you need to go away; drink a nice cup of tea; and come back later, either that or stop pressing the return key so fast.

 
A thread is running that checks to see if there any commands to run; if there are pending commands; it runs one; and then checks again (only one command runs a time in the scheme engine.)

If a user presses the cancellation button; the queue of pending commands is drained; the existing command continues running unless it is a loop or otherwise checks to see if it should cancel itself; in which case it stops.

#### Messages queue

Generally a command that is running will want the web view control to do something; like display some text draw a line; or in general terms; _run any javascript function_ we have defined.

These instructions are sent as messages to the view; by the scheme script that is running in its own thread.

Rather than immediately sending them; these are added to the messages queue.

A process monitors the message queue; and if messages are available sends them down the server side events channel.

The postmessageasstring (web view specific) channel overwhelms the browser; so is not used presently.

The server events channel is more natural and does not crash the control even if hundreds of thousands of messages are sent across it. (I do have a fast computer; your mileage may vary) but the concept remains the same.  
We can send lots of messages without the control dying.

The size of the pending message queue; is the argument y in the display in the window title (x.y) and is typically the larger number.

Note: I am not suggesting it is a _good idea_ to send tens of thousands of messages rapidly to the browser; the same effect can probably be achieved by running a more complicated function in the JavaScript; however I do think that it needs to be possible. The idea after all is to write code in scheme; and for that to use the web control.

Since the messages are in a queue in the C++ application; the message queue can be drained by the cancellation message.

### Preserve the order of messages

We must preserve the order of messages; so messages and commands are added to the back of a queue; and taken from the front; if we do not preserve the order of messages; they will potentially be misinterpreted by the web view control.

This is especially important as posting messages; means that requests and responses are not directly linked.




 



