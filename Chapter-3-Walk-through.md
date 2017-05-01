# Install bootstrap4

Run the au install command to download the package and make the necessary adjustments to the `aurelia.json` file.

`au install bootstrap@4.0.0-alpha.6`

Modify your `aurelia.json` file so that the Tether library is included in the `prepend` section:

```
{
  "name": "my-books",
  "type": "project:application",
  "platform": {
    "id": "web",
    "displayName": "Web",
    "output": "scripts",
    "index": "index.html"
  },
  "transpiler": {
    "id": "babel",
    "displayName": "Babel",
    "fileExtension": ".js",
    "options": {
      "plugins": [
        "transform-es2015-modules-amd"
      ]
    },
    "source": "src/**/*.js"
  },
  "markupProcessor": {
    "id": "minimum",
    "displayName": "Minimal Minification",
    "fileExtension": ".html",
    "source": "src/**/*.html"
  },
  "cssProcessor": {
    "id": "none",
    "displayName": "None",
    "fileExtension": ".css",
    "source": "src/**/*.css"
  },
  "editor": {
    "id": "vscode",
    "displayName": "Visual Studio Code"
  },
  "unitTestRunner": {
    "id": "karma",
    "displayName": "Karma",
    "source": "test/unit/**/*.js"
  },
  "paths": {
    "root": "src",
    "resources": "src/resources",
    "elements": "src/resources/elements",
    "attributes": "src/resources/attributes",
    "valueConverters": "src/resources/value-converters",
    "bindingBehaviors": "src/resources/binding-behaviors"
  },
  "testFramework": {
    "id": "jasmine",
    "displayName": "Jasmine"
  },
  "build": {
    "targets": [
      {
        "id": "web",
        "displayName": "Web",
        "output": "scripts",
        "index": "index.html"
      }
    ],
    "loader": {
      "type": "require",
      "configTarget": "vendor-bundle.js",
      "includeBundleMetadataInConfig": "auto",
      "plugins": [
        {
          "name": "text",
          "extensions": [
            ".html",
            ".css"
          ],
          "stub": true
        }
      ]
    },
    "options": {
      "minify": "stage & prod",
      "sourcemaps": "dev & stage"
    },
    "bundles": [
      {
        "name": "app-bundle.js",
        "source": [
          "[**/*.js]",
          "**/*.{css,html}"
        ]
      },
      {
        "name": "vendor-bundle.js",
        "prepend": [
          "node_modules/bluebird/js/browser/bluebird.core.js",
          "node_modules/aurelia-cli/lib/resources/scripts/configure-bluebird.js",
          "node_modules/tether/dist/js/tether.min.js",
          "node_modules/requirejs/require.js"
        ],
        "dependencies": [
          "aurelia-binding",
          "aurelia-bootstrapper",
          "aurelia-dependency-injection",
          "aurelia-event-aggregator",
          "aurelia-framework",
          "aurelia-history",
          "aurelia-history-browser",
          "aurelia-loader",
          "aurelia-loader-default",
          "aurelia-logging",
          "aurelia-logging-console",
          "aurelia-metadata",
          "aurelia-pal",
          "aurelia-pal-browser",
          "aurelia-path",
          "aurelia-polyfills",
          "aurelia-route-recognizer",
          "aurelia-router",
          "aurelia-task-queue",
          "aurelia-templating",
          "aurelia-templating-binding",
          "text",
          {
            "name": "aurelia-templating-resources",
            "path": "../node_modules/aurelia-templating-resources/dist/amd",
            "main": "aurelia-templating-resources"
          },
          {
            "name": "aurelia-templating-router",
            "path": "../node_modules/aurelia-templating-router/dist/amd",
            "main": "aurelia-templating-router"
          },
          {
            "name": "aurelia-testing",
            "path": "../node_modules/aurelia-testing/dist/amd",
            "main": "aurelia-testing",
            "env": "dev"
          },
          {
            "name": "aurelia-fetch-client",
            "main": "aurelia-fetch-client",
            "path": "../node_modules/aurelia-fetch-client/dist/amd",
            "resources": []
          },
          "jquery",
          {
              "name": "bootstrap",
              "path": "../node_modules/bootstrap/dist",
              "main": "js/bootstrap.min",
              "deps": ["jquery"],
              "exports": "$",
              "resources": [
                  "css/bootstrap.css"
              ]
          }
        ]
      }
    ]
  }
}

***

```
# Install Fontawesome

Run the `npm install` command to download the package and make the necessary adjustments to the `aurelia.json` file. At the time of writing the Aurelia-CLI does not yet support this package.

`au install font-awesome -save`

Modify the `aurelia.json` file to include the font-awesome dependency:

```
{
       ...
        "name": "vendor-bundle.js",
        "prepend": [
          "node_modules/bluebird/js/browser/bluebird.core.js",
          "node_modules/aurelia-cli/lib/resources/scripts/configure-bluebird.js",
          "node_modules/tether/dist/js/tether.min.js",
          "node_modules/requirejs/require.js"
        ],
        "dependencies": [
        ...
          "jquery",
          {
              "name": "bootstrap",
              "path": "../node_modules/bootstrap/dist",
              "main": "js/bootstrap.min",
              "deps": ["jquery"],
              "exports": "$",
              "resources": [
                  "css/bootstrap.css"
              ]
          },
          {
              "name": "font-awesome",
              "path": "../node_modules/font-awesome/css",
              "main": "font-awesome.css"
          }
        ]
      }
    ]
  }
}
```
Generate a new gulp task to copy the fonts from the font-awesome node modules directory to the directory referenced by the font-awesome CSS file:

`au generate task copy-fonts`

Modify the generated project `aurelia_project\tasks\copy-fonts.js` to copy the fonts from the source to destination path:

```
import gulp from 'gulp';
import project from '../aurelia.json';

export default function copyFonts() {
  return gulp.src(project.paths.fontsInput)
    .pipe(gulp.dest(project.paths.fontsOutput));
}
```
Modify the `aurelia.json` file to add the font source and destination paths. These new locations are referenced from the `copy-fonts.js` file.

```
  "paths": {
    ...
    "fontsInput": "./node_modules/font-awesome/fonts/**/*.*",
    "fontsOutput": "./fonts"
  },
```
Modify the `build.js` gulp task (`aurelia_project\tasks\build.js`) to call the new command as a part of the `build` step to ensure that we re-copy the files across every time the solution is modified and needs to be re-built:

```
import gulp from 'gulp';
import transpile from './transpile';
import processMarkup from './process-markup';
import processCSS from './process-css';
import copyFiles from './copy-files';
import copyFonts from './copy-fonts';
import {build} from 'aurelia-cli';
import project from '../aurelia.json';

export default gulp.series(
  readProjectConfiguration,
  gulp.parallel(
    transpile,
    processMarkup,
    processCSS,
    copyFiles,
    copyFonts
  ),
  writeBundles
);

function readProjectConfiguration() {
  return build.src(project);
}

function writeBundles() {
  return build.dest();
}
```
### Reference font-awesome in your app.html file
Modify the app.html file as follows to `require` the font-awesome `CSSResource`:

```
<template>
    <require from="bootstrap/css/bootstrap.css"></require>   
    <require from="font-awesome.css"></require>
    <router-view></router-view>
</template>
```



