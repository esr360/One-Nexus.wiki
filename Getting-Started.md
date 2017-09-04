To develop using One-Nexus, the machine being used to develop must have the following tools installed:

* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Ruby](https://www.ruby-lang.org/en/documentation/installation/)
* [Node.js](https://nodejs.org/en/download/)
* [Ruby Sass](http://sass-lang.com/install) - `gem install sass`
* [Sass-JSON-Vars](https://github.com/vigetlabs/sass-json-vars) - `gem install sass-json-vars`
* [Grunt-Cli](https://github.com/gruntjs/grunt-cli) - `npm install -g grunt-cli`

To get started, obtain a fresh copy of One-Nexus:

```bash
git clone https://github.com/esr360/One-Nexus.git
```

Next, install the required dependencies:

```bash
npm install
```

Finally, build all assets and deploy to a localserver:

```bash
grunt
```

You can now access the deployed app in your browser by visiting http://localhost:3000/ - any changes to the source code will automatically be picked up, re-compiled and re-deployed to the local server on the fly.