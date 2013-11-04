jspm uses the package.json file located in external packages as well as when working on a local project.

When downloading a package, jspm uses the package.json configuration to apply static operations on the package files.

When working on a local project, jspm uses the package.json to track the project configuration and deployment settings.

These package.json configurations extend the existing package.json spec, shared with NPM.

The only new package.json properties defined exclusively by jspm are `dependencyMap`, `dependencyShim`, `deployConfig`, `configFile` and `ignore`.

### jspm package.json properties

* **main**: The default main entry point for the package.
* **dependencyMap**: (eg `"jquery": "jquery@2.0.1"`). This performs two functions:
  1. All local requires in the current external package or project are automatically updated to the new reference, eg `require('jquery') -> require('jquery@2.0.1')`. This applies to all module formats (ES6, AMD, CJS).
  2. When installing, jspm will then also install the dependency from the registry.
* **dependencyShim**: Impose dependencies on existing files. Useful for shimming global scripts. Eg:
  `"js/bootstrap": ["jquery"]`.
* **ignore**: A list of files and directories to ignore in the package.
* **files**: An array of files and directories to include in the package. Files in the `ignore` list are still ignored.
* **directories.lib**: When specified, it is assumed that the entire package is downloaded from this directory only.
* **directories.dist**: When specified, the entire package is downloaded from this directory only, and no other deploy operations are run. To disable any deploy operations being applied, set `directories.dist: "."`.
* **directories.jspm_packages**: When in a local project, provides the path where external packages are to be downloaded. When in an external package, this directory is automatically ignored.
* **configFile**: When in a local project, provides the path to the primary configuration file for the jspm loader.
* **deployConfig**: A configuration object specifying standard simple deployment operations to perform on the package if it is not yet ready for production. Properties defined below.

### Deploy Configuration Options

* **deployConfig.uglify**: Set to `true` to enable [UglifyJS](https://github.com/mishoo/UglifyJS2) minification of all js files in the package. If an object, provides the custom compressor options applied. Uglification provides source maps by default.
* **deployConfig.traceur**: Set to `true` or provide a compilation options object to enable ES6 module syntax to be converted into ES5 with [Traceur](https://github.com/google/traceur-compiler). Includes source map support.
* **deployConfig.transpile**: Set to `true` to transpile ES6 module syntax. Source maps are not currently supported.

When deploy options are specified, the deployment process may fail, in which case the package is reverted to its original form. An error log is provided at `jspm-deploy.log` in this case.

For examples of these package.json properties in use, see the [package-overrides](https://github.com/jspm/registry/tree/master/package-overrides) folder in the jspm registry, where package.json overrides for common libraries are applied.