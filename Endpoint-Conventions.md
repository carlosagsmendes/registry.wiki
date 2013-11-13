### Benefits

jspm endpoints, such as `github:` and `npm:`, provide easy CDN access to libraries.

This removes any need for configuration or installation, making it very easy to get started with using external modules in browsers.

These endpoints also provide a counterpart download module for the [jspm CLI](https://github.com/jspm/jspm-cli), allowing them to work in a conventional package management style.

Endpoints can be created by anyone, and will be accepted into the jspm defaults provided they meet the guidelines outlined here.

### Principles

The core of these conventions is the **single URL principle**, which is that every module name maps to a single URL with a simple mapping rule.

The standard mapping rule of the [jspm loader](https://github.com/jspm/jspm-loader) is:

  `endpoint:repo/path -> https://endpoint-url.com/repo/path.js`

### Example

```javascript
  jspm.import('npm:underscore')
```

gets mapped into a request for `https://npm.jspm.io/underscore.js`.

This request provides the response:
```javascript
  export * from "npm:underscore@1.5.2/underscore";
```

Which in turn gets mapped to the URL `https://npm.jspm.io/underscore@1.5.2/underscore.js`, providing the full module response.

**There is a simple direct mapping from a module name to a URL, and that URL will always return the correct content.**

### How the Endpoint Works

The endpoint dynamically requests the module files it needs as soon as a first request is sent. Careful caching allows the endpoint to minimize round-trip times and ensure only fresh content is delivered.

The server code to create an endpoint from NPM or Github will be open sourced, allowing an endpoint to be created from any underlying file store or service.

### Endpoint Properties

Endpoints are designed to be production-ready based on this single URL principle.

This results in the following properties of the endpoint:

1. Flat version-suffixed folder structure.
2. Shortcut modules for the main entry point, latest and minor version modules.
3. Fine-level cache headers including ETag and maxAge.
4. Module dependencies for a module sent with SPDY push.
5. Package files designed for modularity and optimized for production.

### 1. Flat Version-Suffixed Folder Structure

Unlike NPM, which uses a hierarchical folder structure to manage multiple versions, the nature of the browser environment is that resources need to be shared to minimize bandwith.

Version suffices result in a flat version structure looking like:

<pre>
  - jquery@1.9.1
    - jquery.js
  - jquery@1.9.2
    - jquery.js
  - jquery@2.0.0
    - jquery.js
</pre>

etc. for all packages on the endpoint.

This allows requires of the form:

```javascript
  jspm.import('jquery@1.9.1/jquery')
  jspm.import('jquery@1.9.2/jquery')
  jspm.import('jquery@2.0.0/jquery')
```

### 2. Shortcut Modules

#### Latest Version Shortcut

The next issue we have is that we don't want to have to specify the _main entry point_ and _exact version_ every time we request a module.

We would like to simply write:

```javascript
  jspm.import('jquery');
```

This is where we use the _latest version shortcut module_, `jquery.js`, located in the same flat folder structure:

<pre>
  - <br>jquery.js</br>
  - jquery@1.9.1
    - jquery.js
  - jquery@1.9.2
    - jquery.js
  - jquery@2.0.0
    - jquery.js
</pre>

The contents of this `jquery.js` are:
```javascript
  export * from './jquery@2.0.0/jquery';
```

This is the standard ES6 module alias syntax. It is a redirect for modules, that avoids any duplication in the module registry.

This module is updated each time the latest version of jQuery changes.

#### Minor Version Shortcut

In large applications, version management is critical. How do we manage multiple versions while still adhering to this _single URL principle_?

In the [Semver Specification](http://semver.org/), the last version number is the _patch_ or _revision_. This number is defined only to change _"when you make backwards-compatible bug fixes"_.

Any code will be written and tested against an exact _major_ or _minor_ version.

By locking down dependencies to an exact _major_ and _minor_ version, but allowing changes in the _patch_ version, we maximise the chance of dependency sharing, while ensuring it does not cause breaking changes.

The minor version shortcut can be added to our list of flat dependencies:

<pre>
  - <br>jquery@1.9.js</br>
  - <br>jquery@2.0.js</br>
  - jquery.js
  - jquery@1.9.1
    - jquery.js
  - jquery@1.9.2
    - jquery.js
  - jquery@2.0.0
    - jquery.js
</pre>

The contents of this shortcut are identical to the latest shortcut, and updated each time a new version is added.

**The recommended way of using imports is to always specify this minor version:**

```javascript
  jspm.import('jquery@2.0')
```

### 3. Fine-level Cache Headers

All of these resources are sent with maxAge and ETag headers allowing them to be cached in the browser and revalidated without a full download again.

The latest and minor version shortcuts have a shorter cache expiry. The default expiry settings for the Github and npm CDNs are:

* Latest version module (shortcut module): 1 hour
* Minor version module (shortcut module): 1 day
* Exact version module (the module itself): 1 week

### 4. SPDY Push

When a package file is requested, its immediate dependencies are also provided using SPDY push.

This respects the browser cache, only sending resources that aren't already in the cache.

The tracing of dependencies is designed to understand all module formats. Whether requesting an AMD, CommonJS or ES6 module, the tracer will determine their dependency files and automatically push them, as well as their respective dependencies.

CSS and HTML files can also be traced and served, allowing endpoints to efficiently serve HTML imports and style resources.

### 5. Modular & Production Optimized Files

#### Production Optimizations

For the endpoint to be suitable in production, each file is minified with a source map to ensure optimized delivery.

The use of SPDY push solves the _module bundling problem_ at the most general level, avoiding cache duplication.

More efficient bundling solutions than this are _optimizations_. That is they must be made specific to the exact use case, and cannot be determined without performance measurement or understanding.

Higher-level bundling optimizations should be made at the packaging stage, before the package is hosted on an endpoint.

This is an area that is still being developed, although for most modules SPDY push guarantees a high level of efficiency.

#### Ensuring Configuration-Free Modularity

Global scripts that have dependencies on other globals have their [shim configuration](https://github.com/jspm/jspm-loader) inlined into the module file itself.

This way, all configuration for a module is pre-applied and it isn't necessary for the loader to have any further configuration to use a module. It should just work.

Static optimizations and changes are applied to the module files to allow for this. See the guide on [Configuration Packages for jspm](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm) for more information.

These pre-determined static operations allow most libraries to be converted to be jspm-ready, with relatively little package configuration.