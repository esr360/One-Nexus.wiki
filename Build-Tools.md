One-Nexus currently uses Grunt for all build tools, but in the future will be moving to [NPM Scripts](https://medium.com/valtech-design/using-npm-scripts-to-run-node-sass-443b031b02a).

All of the build commands work out-the-box (after running `npm install` and assuming you have `grunt-cli` installed) without any other configuration - though many aspects of the build tools are configurable.

> Remember you need to have `grunt-cli` installed globally (`npm i -g grunt-cli`)

Generate distribution assets and setup a local server which watches for live changes by running the default `grunt` task. Your built UI will be available at `http://localhost:3000/`.

> Configure your project's Grunt environment via `/build/config.js`

### Available Grunt Tasks

<table class="table">
    <thead>
        <tr>
            <th>Task</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>grunt</td>
            <td>Default grunt tasks; runs the <code>theme</code>, <code>browserSync</code> and <code>watch</code> tasks</td>
        </tr>
        <tr>
            <td>grunt theme</td>
            <td>Generate distribution assets for the default theme</td>
        </tr>
        <tr>
            <td>grunt theme:THEME</td>
            <td>Generate distribution assets for a specified theme</td>
        </tr>
        <tr>
            <td>grunt themes</td>
            <td>Generate distribution assets for all themes</td>
        </tr>
        <tr>
            <td>grunt lint</td>
            <td>Run JavaScript and Sass code linting</td>
        </tr>
        <tr>
            <td>grunt test</td>
            <td>Run JavaScript and Sass unit tests</td>
        </tr>
        <tr>
            <td>grunt docs</td>
            <td>Generate SassDoc and JSDoc from source files</td>
        </tr>
    </tbody>
</table>

### Available Grunt Options

Using the [grunt.option](http://gruntjs.com/api/grunt.option) API, you can pass several parameters on the command line when running the above tasks:

#### Theme

```bash
grunt --theme=AnotherTheme
```

#### Env

Set your development environment; either `dev` or `prod`. This determines whether generated assets should be minified or not, as well as whether or not source maps should be generated.

```bash
grunt --env=prod
```

You can combine options (this is thanks to [nopt-grunt-fix](https://www.npmjs.com/package/nopt-grunt-fix), and is not a standard feature of Grunt):

```bash
grunt --theme=AnotherTheme --env=prod
```