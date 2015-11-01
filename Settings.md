The configuration file(s) directory should be determined from multiple options in this order:
* CLI options
* Compile-time constant override
* XDG config directory

It will include:

* **Graphics options**: screen size
* **Input options**: key mapping
* **Data option**: data directory override (optional)

As for the configuration format... toml?