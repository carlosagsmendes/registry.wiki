When downloading a package, jspm uses the package.json configuration to apply static operations on the package files.

These configurations utilize existing package.json configurations where possible (eg `main`, `directories`), and define new configuration options where absolutely necessary.

The new package.json properties defined by jspm are:
* **browserMain**: Allow a separate main entry point for browser environments.
* **dependencyMap**: Provides a dependency mapping, most useful for version maps (eg `"jquery": "jquery@2.0"`).
* **dependencyShim**: Allows the dependencies of an existing file to be specified. Useful in making global scripts dependent on jquery for example.
* **buildConfig**: A custom object containing build configurations for the project.

As well as these properties, jspm also uses the following existing package.json properties:
* **main**: The default main entry point for the package, when **browserMain** is not present.
* **directories.lib**: When specified, it is assumed that the entire package is downloaded from this directory only.
* **directories.build**: When specified, the entire package is downloaded from this directory only, and no other build operations are run.

For examples of these package.json properties in use, see the [package-overrides](https://github.com/jspm/registry/tree/master/package-overrides) folder in the jspm registry, where package.json overrides for common libraries are applied.
