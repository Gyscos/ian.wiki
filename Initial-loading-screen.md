This screen is only shown when launching the game. It is divided in two parts:
* `birth`: uses no resource, it only loads the resources for the next part
* `loading`: it loads the resource to really start the game, while showing a smooth loading animation

Both parts needs to be smooth and provide a linear progress indicator (no longer stuck at 99%...).

Loading will be done in a separate thread, and report the progress to the main thread.

To provide true linear progress indication, a preparation setup is required:

The loader reports its non-linear progress though a fixed number of ticks.
Time of ticks are recorded once and used to configure a mapper that linearizes the visible progress.
Example: let's say ticks are emitted at 1s, 2s, 3s, 4s, and 10s. Instead of mapping these ticks to (20,40,60,80,100)% and being stuck at 80% half of the time, it will correctly map ticks (1,2,3,4,5) to (10,20,30,40,100)%. It might also smoothly interpolate between two ticks if needed.

This mostly-linear (but maybe not smooth) progress should then drive the animation progression. The animation must be constantly moving (to show the game did not freeze), and support "event" progresses to trigger new actions. For example, pulsating shapes that emerge from the background according to the progress.

Bonus: natural transition from the end of the loading screen to the initial game screen.
