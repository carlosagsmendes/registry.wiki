# Package.json Specification

This guide covers how to configure packages for jspm compatibility, describing the package.json configuration options. If you are stuck, or would like to request help with getting a package configured for jspm, simply post an issue to the registry repo here.

When requesting a package, either downloaded with the CLI or through a CDN endpoint, jspm uses certain optional package.json configuration properties to be able to understand the package.

These package.json configurations extend the existing package.json spec, shared with npm.

### Finding the Package Source

For a given package, we need to work out where it is located. Currently the endpoints supported are GitHub and npm. It is important to ensure that the package source is well-maintained and ideally an official repository for the package. Otherwise the package will go out of date over time.

#### npm

Packages hosted on npm are best to use because they are normally small and already configured correctly to work minified and with their dependencies managed through jspm.

When using npm, most of the steps here can be skipped, and one can get straight to just testing the repo.

#### GitHub

When using a package from GitHub one has to consider file size quite carefully.

* Try cloning the repo and see how long it takes. This will be replicated every time someone downloads this package, so ensure this isn't too big.
* For GitHub projects that use GitHub Releases, these release archives are used instead of cloning the git repo. So this is quicker. This method is used with Bootstrap for example.

Having worked out the package name, it will be something like `github:some/repo` or `npm:repo`. Now we can start testing package configuration.

### Testing Configuration

The [jspm CLI](https://github.com/jspm/jspm-cli) provides an option to specify the package override for testing.

Simply add the `-o` option to an install to set the package override:

```
jspm install github:twbs/bootstrap -o "{ registry: 'jspm', main: 'js/bootstrap', shim: { 'js/bootstrap': ['jquery'] } }"
```

*Note:* the registry property of the override is needed only in command-line overrides when dealing with non-npm packages, but not required when publishing overrides to the registry where it is detected automatically. 

Once tested the exact override can then be included in the [registry with a pull request](https://github.com/jspm/registry#submitting-a-package-override).

The options for these overrides are described in the rest of this document.

### Prefixing Configuration

When creating a package.json file for a package, sometimes it can be necessary to separate the jspm-specific configuration from npm or other systems.

The `jspm` package.json property allows us to do this:

```json
{
  "name": "my-package",
  "jspm": {
    "main": "jspm-main"
  }
}
```

When processed, the `jspm` property is treated as an override of the underlying package.json itself.

You may wish to use the `jspm` property for all jspm configuration, or not use it at all - this is entirely your own preference.

### Package Files

The first thing to consider is what package files jspm is using for the package. Most packages have different folders for testing and development, so it is important to indicate exactly where our module files are to be used.

#### directories.lib

If the main module files for use are all in a folder within the package, we can set this folder with the `directories.lib` option.

For example, if we had the main libraries in a folder called `src`, we would write:

```javascript
{
  "directories": {
    "lib": "src"
  }
}
```

jspm will now only use this folder within the package. All file paths will now be relative to this lib folder.

Here's another example. Suppose you have the following override, notice the repetitive `dist/famous-angular`:

```javascript
{
    "registry": "jspm",
    "main": "dist/famous-angular",
    "dependencies": {
        "famous": "^0.3.0",
        "angular": "^1.2.0",
        "css": "*"
    },
    "shim": {
        "dist/famous-angular": {
            deps: ["./famous-angular.css!"]
        }
    }
}
```

You can change that to the following to avoid repeating the `dist/` directory in `main:` and `shim:`:

```javascript
{
    "registry": "jspm",
    "directories" : {
        "lib": "dist"
    },
    "main": "famous-angular",
    "dependencies": {
        "famous": "^0.3.0",
        "angular": "^1.2.0",
        "css": "*"
    },
    "shim": {
        "famous-angular": {
            deps: ["./famous-angular.css!"]
        }
    }
}
```

#### files

Just like npm, if there are only a few files (or folders) to include, they can be individually listed in a files array.

This array also supports glob patterns.

#### ignore

Also like npm, if there are certain specific files or folders to ignore, they can be listed in an array.

Both `files` and `ignore` are applied before using the `directories.lib` so should still include the `lib` path.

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

Typically semver-compatible versions should be used of the form `^x.y.z`. The full description of allowed version formats are described in the version section on [https://jspm.io](https://jspm.io).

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

`exports` is [detected automatically by the SystemJS loader](https://github.com/systemjs/systemjs#global-module-format-support) as any globals written by the script. In most cases this detection will work out correctly.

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

Only very simple build operations are run for production preparation as a convenience.

The build operations are individually applied to all ".js" files in the package. If the build operations fail for a specific file, that file is reverted and a full error log is provided at `jspm-build.log` at the root of the package for all failed operations when on the CDN.

#### buildConfig.minify

Set to `true` to enable [UglifyJS](https://github.com/mishoo/UglifyJS2) minification of all js files in the package. Uglification provides source maps by default.

Packages from npm are automatically minified, and don't need to specify this config.

#### buildConfig.transpile

Set to `true` to enable ES6 module syntax to be converted into ES5 and AMD with [Traceur](https://github.com/google/traceur-compiler). Includes full source map support.

#### directories.dist

If a package has already been built by the [jspm CLI](https://github.com/jspm/jspm-cli), the `buildConfig` options will be present, but we don't want to apply them again.

Setting `directories.dist`, this folder will be used for the package, just like setting `directories.lib`, except that no package operations will be applied.