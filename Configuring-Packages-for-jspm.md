When requesting a module from a package, either downloaded with the CLI or through a CDN endpoint, jspm uses the package.json configuration to apply static operations on the package files.

These package.json configurations extend the existing package.json spec, shared with npm.

This forms a central configuration where `map`, `shim` and other configurations can be defined at the package level, instead of needing to be manually created each time. This is a key component of true package modularity.

To make existing libraries work with jspm, there is a [package.json override service](https://github.com/jspm/registry#2-packagejson-overrides-package_overrides) provided by the jspm registry, which is supported by both the Github and npm jspm endpoints.

This allows setting package.json options in the jspm registry for these packages, even without access to the actual packages (although a pull request would still be preferable).

Some examples of package.json overrides for common libraries:
* [Bootstrap](https://github.com/jspm/registry/blob/master/package-overrides/github/twbs/bootstrap%403.0.2.json)
* [Backbone Marionette](https://github.com/jspm/registry/blob/master/package-overrides/github/marionettejs/backbone.marionette%401.2.2.json)

The properties used by jspm are:

* **main**: The default main entry point for the package.
* **dependencyMap**: (eg `"jquery": "jquery@2.0.1"`). This performs two functions:
  1. All local requires in the current external package or project are automatically updated to the new reference, eg `require('jquery') -> require('jquery@2.0.1')`. This applies to all module formats (ES6, AMD, CJS).
  2. When installing, jspm will then also install the dependency from the registry.
* **shim**: Impose dependencies on existing files. Useful for shimming global scripts. Eg;
  `"js/bootstrap": ["jquery"]`.
  This is identical to the [shim configuration](https://github.com/jspm/jspm-loader#shim-configuration) in the jspm loader.
* **ignore**: A list of files and directories to ignore in the package.
* **files**: An array of files and directories to include in the package. All other files are ignored, and files in the `ignore` list are still ignored.
* **directories.lib**: When specified, it is assumed that the entire package is downloaded from this directory only.
* **directories.dist**: When specified, the entire package is downloaded from this directory only, and no other build operations are run.
* **buildConfig**: A configuration object specifying standard simple build operations to perform on the package if it is not yet ready for production. Properties defined below.
* **buildConfig.uglify**: Set to `true` to enable [UglifyJS](https://github.com/mishoo/UglifyJS2) minification of all js files in the package. If an object, provides the custom compressor options applied. Uglification provides source maps by default.
* **buildConfig.traceur**: Set to `true` or provide a compilation options object to enable ES6 module syntax to be converted into ES5 with [Traceur](https://github.com/google/traceur-compiler). Includes source map support.
* **buildConfig.transpile**: Set to `true` to transpile ES6 module syntax. Source maps are not currently supported.

_These properties can also be provided within a `"jspm"` package.json property, for packages that don't want to litter the base-level of the package.json, although this is discouraged._

### Package download steps

The properties are applied in the following order:

1. The entire package is downloaded.
2. If any files or folders in the `files` array are specified, all other files and folders are removed.
3. If any files or folders in the `ignore` array are specified, these are removed.
4. If a `directories.dist` folder is provided, this folder is taken to be the package, and no further steps are applied.
5. If a `directories.lib` folder is provided, this folder is used as the base folder for the package.
6. If a `buildConfig` is provided, build operations are then run.

When build options are specified, the build process may fail, in which case the package is reverted to its original form. An error log is provided at jspm-build.log in this case. This applies both with on the CDN and when using the CLI.

Further examples of jspm package.json files for common libraries can be found in the [package overrides](https://github.com/jspm/registry/tree/master/package-overrides) section of the registry.