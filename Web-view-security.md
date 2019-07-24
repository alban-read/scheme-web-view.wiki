## Web view security

There is some security advice on the Microsoft web site that needs to be considered.

Presently: I am having some problems understanding what the threat is we are protecting ourselves against.

It seems likely that if a process is forging messages to our web view control we have had it.

Need to think more about what _checking the source of a message_ is actually protecting us against.

Even more implausible is the belief that using JSON adds security; JSON is just as much text as other text is.

To achieve any security between the host and the control; I imagine the host would need to inject a cryptographic function into the controls base document script; and check that each message over the message handler was signed; it is not clear to me what that would really achieve either.

How do you gain control to send web messages to an other application?

Are web controls; open to being sent messages from other unrelated process ?

Some thing to test; I guess.













