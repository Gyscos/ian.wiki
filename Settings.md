The configuration file(s) directory should be determined from multiple options in this order:
* CLI options
* Compile-time constant
  * Defaults to `XDG_CONFIG_HOME/ian`, or `$HOME/.config/ian` if not set.

It will include:

* **Graphics options**: screen size
* **Input options**: key mapping
* **Data option**: data directory override (optional)

As for the configuration format... toml?