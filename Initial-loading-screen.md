This screen is only shown when launching the game. It is divided in two parts:
* `birth`: uses no resource, it only loads the resources for the next part
* `loading`: it loads the resource to really start the game, while showing a smooth loading animation

Both parts needs to be smooth and provide a linear progress indicator (no longer stuck at 99%...).

Loading will be done in a separate thread, and report the progress to the main thread.

##  Modelisation

A task is considered as a succession of a fixed number `N` of indivisible small steps. The only information provided by a task is the last step completed. A single task always go through its steps in the same order.

* In a given configuration `C`, let's consider the time after which each step `i` is complete: `T(C,i), for i in [0,N]`.

  * *Trivial properties*: `T(C,0) = 0`, and `i < j => T(C,i) <= T(C,j)`.

* At a given `t`, only `T(C,i) for all i s.t T(C,i) < t` are known. Let's call `n(C, t)` the highest such `i`: 

  * `n(C, t) = max(i) s.t T(C,i) < t`

* The ideal goal is to have a smooth progress indicator: 

  * `P_smooth(C, t) = t / T(C,N)`, when `T(C,N)` is unknown.

## Linearisation

Let's first try to get a step progress estimation:

* `P_step(C, t) = T(C,n(C, t)) / T(C, N)`.

### Simplification

To simplify the problem, we will make one more assumptions:

* `T(C,i) = K(C) * T(i)` where `K(C)` is a configuration-dependent constant, and `T(i)` is configuration-independent.
* Thus:

  ```
P_step(C,t) = (K(C) * T(n(C,T))) / (K(C) * T(N))
   P_step(C,t) = T(n(C,t)) / T(N) = P(n(C,T))
```
  * Given `n(C,T)`, the progress is independent of the configuration.

We can then pre-compute `P(i)` for all `i`, since it does not depend on a particular configuration.

In practice, the loader will report its non-linear progress though a fixed number of ticks, representing the steps from a task in the model above.

*Example*: let's say ticks are emitted at 1s, 2s, 3s, 4s, and 10s. Instead of mapping these ticks to (20,40,60,80,100)% and being stuck at 80% half of the time, it will correctly map ticks (1,2,3,4,5) to (10,20,30,40,100)%. It might also smoothly interpolate between two ticks if needed.

This mostly-linear (but maybe not smooth) progress should then drive the animation progression. The animation must be constantly moving (to show the game did not freeze), and support "event" progresses to trigger new actions. For example, pulsating shapes that emerge from the background according to the progress.

Bonus: natural transition from the end of the loading screen to the initial game screen.