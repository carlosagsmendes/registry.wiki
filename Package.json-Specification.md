jspm uses the package.json file located in external packages as well as when working on a local project.

When downloading a package, jspm uses the package.json configuration to apply static operations on the package files.

When working on a local project, jspm uses the package.json to track the project configuration and build.

These package.json configurations extend the existing package.json spec, shared with NPM.

The only new package.json properties defined exclusively for jspm are:
* **dependencyMap**: (eg `"jquery": "lib:jquery@2.0"`). This performs two functions:
  1. All requires are statically updated in the code to the new reference, eg `require('jquery') -> require('lib:jquery@2.0')`. This applies to all module formats (ES6, AMD, CJS).
  2. When installing, jspm will then also install the dependency from the registry.
* **dependencyShim**: Impose dependencies on existing files. Useful for shimming global scripts. Eg:
  `"js/bootstrap": ["jquery"]`.
* **jspmConfig**: When in a local project, provides the path to the primary configuration file for the jspm loader.

jspm then uses the following existing package.json properties:
* **main**: The default main entry point for the package.
* **directories.lib**: When specified, it is assumed that the entire package is downloaded from this directory only.
* **directories.build**: When specified, the entire package is downloaded from this directory only, and no other build operations are run.
* **directories.jspmLib**: When in a local project, provides the path where external packages are to be downloaded.
* **config.uglify**: Provides [UglifyJS](https://github.com/mishoo/UglifyJS2) minification compressor options applied to all js files in the package. If not present, default uglification options are used. Set to false to disable uglification. Uglification provides source maps by default.
* **config.traceur**: Set to `true` or provide a compilation options object to enable ES6 module syntax to be converted into ES5 with [Traceur](https://github.com/google/traceur-compiler). Includes source map support.
* **config.transpile**: Set to `true` to transpile ES6 module syntax. Source maps are not currently supported.

For examples of these package.json properties in use, see the [package-overrides](https://github.com/jspm/registry/tree/master/package-overrides) folder in the jspm registry, where package.json overrides for common libraries are applied.