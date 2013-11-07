jspm uses the package.json file located in external packages as well as when working on a local project.

When downloading a package, jspm uses the package.json configuration to apply static operations on the package files.

When working on a local project, jspm uses the package.json to track the project configuration and build settings.

These package.json configurations extend the existing package.json spec, shared with NPM.

The only new package.json properties defined exclusively by jspm are `dependencyMap`, `shim`, `buildConfig`, `configFile` and `ignore`.

### jspm package.json properties

* **main**: The default main entry point for the package.
* **dependencyMap**: (eg `"jquery": "jquery@2.0.1"`). This performs two functions:
  1. All local requires in the current external package or project are automatically updated to the new reference, eg `require('jquery') -> require('jquery@2.0.1')`. This applies to all module formats (ES6, AMD, CJS).
  2. When installing, jspm will then also install the dependency from the registry.
* **shim**: Impose dependencies on existing files. Useful for shimming global scripts. Eg:
  `"js/bootstrap": ["jquery"]`.
* **ignore**: A list of files and directories to ignore in the package.
* **files**: An array of files and directories to include in the package. Files in the `ignore` list are still ignored.
* **directories.lib**: When specified, it is assumed that the entire package is downloaded from this directory only.
* **directories.dist**: When specified, the entire package is downloaded from this directory only, and no other build operations are run. To disable any build operations being applied, set `directories.dist: "."`.
* **directories.jspm_packages**: When in a local project, provides the path where external packages are to be downloaded. When in an external package, this directory is automatically ignored.
* **configFile**: When in a local project, provides the path to the primary configuration file for the jspm loader.
* **buildConfig**: A configuration object specifying standard simple build operations to perform on the package if it is not yet ready for production. Properties defined below.

### Build Configuration Options

* **buildConfig.uglify**: Set to `true` to enable [UglifyJS](https://github.com/mishoo/UglifyJS2) minification of all js files in the package. If an object, provides the custom compressor options applied. Uglification provides source maps by default.
* **buildConfig.traceur**: Set to `true` or provide a compilation options object to enable ES6 module syntax to be converted into ES5 with [Traceur](https://github.com/google/traceur-compiler). Includes source map support.
* **buildConfig.transpile**: Set to `true` to transpile ES6 module syntax. Source maps are not currently supported.

When build options are specified, the build process may fail, in which case the package is reverted to its original form. An error log is provided at `jspm-build.log` in this case.

For examples of these package.json properties in use, see the [package-overrides](https://github.com/jspm/registry/tree/master/package-overrides) folder in the jspm registry, where package.json overrides for common libraries are applied.