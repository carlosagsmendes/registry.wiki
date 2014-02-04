# Package.json Specification

This guide covers how to configure packages for jspm compatibility, describing the package.json configuration options. If you are stuck, or would like to request help with getting a package configured for jspm, simply post an issue to the registry repo here.

When requesting a package, either downloaded with the CLI or through a CDN endpoint, jspm uses certain optional package.json configuration properties to be able to understand the package.

These package.json configurations extend the existing package.json spec, shared with npm.

Most packages on npm will typically work without custom configuration, while most packages on GitHub will need configuration applied.

If configuring an existing package without permissions to its package.json, [test the package overrides with the jspm CLI](#testing-package-overrides) before publishing the configuration to the [jspm package override service](#package-overrides) to enable jspm compatibility while the pull request to the original repo is pending.

### Package Files

The first thing to consider is what package files jspm is using for the package. Most packages have different folders for testing and development, so it is important to indicate exactly where our module files are to be used.

#### directories.lib

If the main module files for use are all in a folder within the package, we can set this folder with the `directories.lib` option.

For example, if we had the main libraries in a folder called `lib`, we would write:

```javascript
{
  "directories": {
    "lib": "lib"
  }
}
```

jspm will now only use this folder within the package. All file paths will now be relative to this lib folder.

#### files

Just like npm, if there are only a few files (or folders) to include, they can be individually listed in a files array.

#### ignore

Also like npm, if there are certain specific files or folders to ignore, they can be listed in an array.

Both `files` and `ignore` are applied after any `directories.lib` and are relative to this folder if provided.

### Package Module Format

While jspm will detect the module format automatically and accurately in the majority of cases, it is typically best to include the module format.

#### format

Options are `es6`, `amd`, `cjs` and `global`.

### Main Entry Point

#### main

This is the module name of the main entry point of the package. It isn't necessary to include the `.js` extension, or start the name with relative syntax (`./`), although this will still work.

#### browser

If this package has different entry points for the browser and the server, the `browser` property can specify the main entry point for jspm to use instead.

_This property can also be provided as an object, which is treated equivalently to [map configuration](#map-configuration), for Browserify support of this same property._

### Package Dependencies

#### registry

jspm only understands dependencies in the context of a registry. Without a registry set, jspm will ignore the dependencies.

When loading packages from npm, jspm will set the default registry to `npm`, and treat the dependencies accordingly.

When loading packages from other endpoints, the registry must be set explicitly to `jspm` to enable the dependencies and allow for jspm registry support.

#### dependencies

When the registry is set to `npm`, the dependencies object is treated as described by the npm specification (https://npmjs.org/doc/json.html#dependencies). As the dependencies are mapped into a jspm-compatible form, support for complex version ranges and file-based URLs is not included. Most dependency forms are supported though.

The `jspm` registry allows dependencies of the following forms:

* `name: version`
* `name: name@version`
* `name: endpoint:name@version`

Typically semver-compatible versions should be used of the form `^x.y.z`. The full description of allowed version formats are described in the [version section of the SystemJS endpoint guide]().

### Shim Configuration

Existing browser scripts written as globals need shim configuration to work properly in a modular environment. This configuration is identical to the way it is defined in other loaders such as RequireJS.

#### shim

To shim a file `some/global.js` within the package, we can write:

```json
{
  "shim": {
    "some/global": {
      "deps": ["jquery"],
      "exports": "globalExportName"
  }
}
```

Both `deps` and `exports` are optional.

`exports` is [detected automatically by the SystemJS loader](https://github.com/systemjs/systemjs#automatic-global-detection) as any globals written by the script. In most cases this detection will work out correctly.

The shortcut form of `"some/global": ["jquery"]` is also supported if there is no `exports`.

### Map Configuration

This configuration option is rarely used since `dependencies` covers most rewriting needs. But sometimes internal requires within a module need to be rewritten in various other ways.

#### map

Map configuration will rewrite internal requires to point to different local or external modules.

Consider a package which includes its own dependency, `dep` located at `third_party/dep`. It could have a require statement internally something like:

```javascript
  require('dep');
```

In order to use the local version, we can write:

```json
{
  "map": {
    "dep": "./third_party/dep"
  }
}
```

Map configuration can also reference external packages without the `./`.

### Build Configuration

### Build Configuration

Only very simple build operations are run for production preparation as a convenience.

The build operations are individually applied to all ".js" files in the package. If the build operations fail for a specific file, that file is reverted and a full error log is provided at `jspm-build.log` at the root of the package for all failed operations when on the CDN.

#### buildConfig.minify

Set to `true` to enable [UglifyJS](https://github.com/mishoo/UglifyJS2) minification of all js files in the package. Uglification provides source maps by default.

#### buildConfig.transpile

Set to `true` to enable ES6 module syntax to be converted into ES5 and AMD with [Traceur](https://github.com/google/traceur-compiler). Includes full source map support.

#### directories.dist

If a package has already been built by the [jspm CLI](https://github.com/jspm/jspm-cli), the `buildConfig` options will be present, but we don't want to apply them again.

Setting `directories.dist`, this folder will be used for the package, just like setting `directories.lib`, except that no package operations will be applied.

### Package Overrides

To make existing packages work with jspm, it isn't always possible to have access to the package.json file for modifications.

jspm provides a [package.json override service](https://github.com/jspm/registry#2-packagejson-overrides-package_overrides) for this, which is supported by both the GitHub and npm endpoints, although a pull request is still be preferable

Some examples of package.json overrides for common packages:
* [Bootstrap](https://github.com/jspm/registry/blob/master/package-overrides/github/twbs/bootstrap%403.0.2.json)
* [Backbone Marionette](https://github.com/jspm/registry/blob/master/package-overrides/github/marionettejs/backbone.marionette%401.2.2.json)

Further examples of jspm package.json files for common packages can be found in the [package overrides](https://github.com/jspm/registry/tree/master/package-overrides) section of the registry. Pull requests are encouraged.

### Testing Package Overrides

Package overrides may take some testing to get exactly the right configuration. The [jspm CLI](https://github.com/jspm/jspm-cli) provides an option to specify the package override for testing in this way.

Simply add the `-o` option to an install to set the package override:

```
jspm install github:twbs/bootstrap -o "{ main: 'js/bootstrap', shim: { 'js/bootstrap': ['jquery'] } }"
```

Once tested the exact override can then be included in the [jspm Registry](https://github.com/jspm/registry) with a pull request.