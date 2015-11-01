Directory for static data (textures, level designs, ...) will be found from multiple options in this order:
* CLI parameter
* Config file override
* Compile-time constant
  * Defaults to local `assets` directory for development
  * Uses `XDG-data-dirs` in production, or `/usr/share/ian` if not set