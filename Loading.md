# Loading

There are two main loading phases: the initial loading screen, and the backround loading before any level.
Both of those aim to keep a constant framerate during the actual loading time.

In both cases, the actual loading is done in a separate thread. The `update` methods simply checks the progress. This is because loading a single resource from disk may take more than the few milliseconds allowed between two frames.

To be smooth and provide true linear progress indication, a offline setup is required:
* The loader reports its non-linear progress though a fixed number of ticks.
* Time of ticks are recorded once and used to configure a mapper that linearizes the visible progress.

Example: let's say ticks are emitted at 1s, 2s, 3s, 4s, and 10s. Instead of mapping these ticks to (20,40,60,80,100)% and being stuck at 80% half of the time, it will correctly map ticks (1,2,3,4,5) to (10,20,30,40,100)%. It might also smoothly interpolate between two ticks if needed.

This mostly-linear (but maybe not smooth) progress should then drive the animation progression.
The animation must be constantly moving (to show the game did not freeze), and support "event" progresses to trigger new actions. For example, pulsating shapes that emerge from the background according to the progress.

Bonus: natural transition from the end of the loading screen to the initial game screen.