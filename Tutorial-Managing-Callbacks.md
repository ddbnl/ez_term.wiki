There are many types of callbacks. We will discuss each of them.
There is one import thing to mention right away: callbacks in general are executed in the main
thread. This means that callbacks are expected to return immediately. Callbacks that only manage
the UI will return immediately and can be used normally. If you want to use a callback to run your
app (i.e. code that blocks and does not return immediately), you can use a callback to spawn a [[Threaded task|Tutorial-Threaded-Tasks]]. We will learn more about this
in the sections coming up, but it is important to keep in mind that callbacks should never block.

Now, let's look at the general structure of callbacks.

# Continue

The general tutorial continues with: [[Callback Structure|Tutorial-Callback-Structure]].