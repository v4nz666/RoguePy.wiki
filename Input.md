Provides support for defining sets of inputs, as well as several predefined InputHandler

***

[[InputHandler]]  

Basic Input handler, ignores all input. The base class from which all InputHandlers derive.

***

[[BlockingKeyboardHandler]]  

A blocking (waits for input from the user) keyboard handler.

***

[[NonBlockingKeyboardHandler]]  
A non-blocking keyboard handler. Returns immediately if no key has been pressed. Check the gotInput property to see whether a key was handled or not.
