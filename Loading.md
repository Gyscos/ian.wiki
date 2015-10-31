# Loading

There are two main loading phases: the initial loading screen, and the backround loading before any level.
Both of those aim to keep a constant framerate during the actual loading time.

In both cases, the actual loading is done in a separate thread. The `update` methods simply checks the progress. This is because loading a single resource from disk may take more than the few milliseconds allowed between two frames.