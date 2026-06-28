# what-is-event-loop-in-browser

# What are you, JS?
a single-threaded non-blocking asynchronous concurrent language.
I have a call stack, an event loop, a callback queue, some other apis and stuff.

# Hey v8
Do you have a call stack, an event loop, a callback queue, some other apis and stuff?
I have a call stack and a heap. WTF are those other things.

![v8](v8.png)
![in chrome](chrome.png)
# Call stack
![visualize call stack](callstack.png)

# blocking
![alt text](blocking.png)

# the solution? asynchronous callbacks
![alt text](callback.png)
then put it to task queue instead of stack, and when stack empty, put each task queue to stack and execute before put another task, it is because of the design, it is hard to put task right into the stack
![alt text](taskqueue.png)

# render queue have more priority than callback loop
![alt text](renderqueue.png)
# FAQ

# References
What the heck is the event loop anyway? | Philip Roberts | JSConf EU - https://www.youtube.com/watch?v=8aGhZQkoFbQ