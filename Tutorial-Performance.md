When it comes to performance common sense applies, but there's a few points to make:

- Performance should be tested in release mode (cargo run --release); it makes an enormous difference 
compared to debug.
- Call updates on individual widget states when you change them, rather than calling for a 
global redraw.
- Make sure all callbacks and scheduled tasks return immediately (UI manipulation is always safe);
use a threaded task for all functions that block, such as longer running functions of your app.


# End of tutorial

This ends the tutorial. 

To see more EzTerm in action, see the [[Reference|Reference]]. 

For the details on all widgets, properties and callbacks, see [[Examples|Examples]].