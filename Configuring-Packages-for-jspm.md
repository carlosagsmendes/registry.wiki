When requesting a package, either downloaded with the CLI or through a CDN endpoint, jspm uses certain optional package.json configuration properties to be able to understand the package.

These package.json configurations extend the existing package.json spec, shared with npm.

Most libraries on npm will typically work without custom configuration, while most libraries on GitHub will need configuration applied.

This guide aims to describe how to configure packages for jspm. If you are stuck, or would like to request help with getting a package configured for jspm, simply post an issue to the registry repo here.

### Package Configuration

There are two classes of configuration:
* Package Loader Configuration
* Package Static Configuration

The loader configuration allows the [jspm Loader](https://github.com/jspm/jspm-loader) to understand how to treat the package. The static configuration sets how to download and prepare a package for use.

_These properties can also be provided within a `"jspm"` package.json property, for packages that don't want to litter the base-level of the package.json, although this is discouraged._

### Package Overrides

To make existing libraries work with jspm, it isn't always possible to have access to the package.json file for modifications.

jspm provides a [package.json override service](https://github.com/jspm/registry#2-packagejson-overrides-package_overrides) for this, which is supported by both the GitHub and npm endpoints, although a pull request is still be preferable

Some examples of package.json overrides for common libraries:
* [Bootstrap](https://github.com/jspm/registry/blob/master/package-overrides/github/twbs/bootstrap%403.0.2.json)
* [Backbone Marionette](https://github.com/jspm/registry/blob/master/package-overrides/github/marionettejs/backbone.marionette%401.2.2.json)

Further examples of jspm package.json files for common libraries can be found in the [package overrides](https://github.com/jspm/registry/tree/master/package-overrides) section of the registry. Pull requests are encouraged.

### Testing Package Overrides

Package overrides may take some testing to get exactly the right configuration. The [jspm CLI](https://github.com/jspm/jspm-cli) provides an option to specify the package override for testing in this way.

Simply add the `-o` option to an install to set the package override:

```
jspm install github:twbs/bootstrap -o "{ main: 'js/bootstrap', shim: { 'js/bootstrap': ['jquery'] } }"
```

Once tested the exact override can then be included in the [jspm Registry](https://github.com/jspm/registry) with a pull request.

### Loader Configuration Options

Modularizing this configuration is a crucial concept in making packages easy to install and use.

These core configuration options are:

```javascript
{
  "main": "index", // the main entry point for the package
  "format": "amd", // the module format of the package
  "map": {}, // custom map config for the package
  "shim": {}, // custom shim config for global modules in the package
}
```

[The jspm loader documentation](https://github.com/jspm/jspm-loader#package-configuration) describes the mechanics of these four package configurations in detail.

By default jspm will trace all ".js" files in the package for modular dependencies. Any external dependencies discovered will be downloaded when using the download tool. Map configuration allows these to be adjusted. To ensure dependencies of test frameworks aren't included, ensure the `test` folders are excluded in the static options.

### Static Configuration Options

The package is downloaded into jspm, including all files, with the following steps:

1. The entire package is downloaded.
2. If any files or folders in the `files` array are specified, all other files and folders are removed.
3. If any files or folders in the `ignore` array are specified, these are removed.
4. If a `directories.dist` folder is provided, this folder is taken to be the package, and no further steps or build operations are applied.
5. If a `directories.lib` folder is provided, this folder is used as the base folder for the package.
6. If a `buildConfig` is provided, build operations are then run.

### Build Configuration

Only very simple build operations are run for production preparation as a convenience. These are:

* **buildConfig.uglify**: Set to `true` to enable [UglifyJS](https://github.com/mishoo/UglifyJS2) minification of all js files in the package. If an object, provides the custom compressor options applied. Uglification provides source maps by default.
* **buildConfig.traceur**: Set to `true` or provide a compilation options object to enable ES6 module syntax to be converted into ES5 with [Traceur](https://github.com/google/traceur-compiler). Includes source map support.
* **buildConfig.transpile**: Set to `true` to transpile ES6 module syntax. Source maps are not currently supported.

The build operations are individually applied to all ".js" files in the package. If the build operations fail for a specific file, that file is reverted and a full error log is provided at jspm-build.log at the root of the package for all failed operations. This applies both with on the CDN and when using the CLI.