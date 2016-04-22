### Environment
The following are instructions for installing Rodan Client on a Linux environment. For Windows or Mac the steps should be relatively similar except for commands such as `git` or `npm`.

For the instructions below, we'll assume that you are `user` logged on `computer` and working in your `~` (home) directory.

_Note: You can see a description of files and directories that are included in the repository [here](Files)._

### 1. Install Node.js
Rodan Client uses [Node.js](https://nodejs.org/en/) for many of its dependencies. Installation instructions for various platforms can be found [here](https://nodejs.org/en/download/package-manager/).

### 2. Install latest version of npm
[npm](https://www.npmjs.com/) is a package manager for JavaScript. When Node.js is installed, npm is also installed, but not necessarily the latest version. It is recommended that you install version 3.8.2 or later. Instructions for updating npm can be found [here](https://docs.npmjs.com/getting-started/installing-node).

### 3. Clone the repository
The Rodan Client source is hosted on GitHub (which you probably already knew).
```
user@computer:~$ git clone https://github.com/DDMAL/rodan-client.git
```

### 4. Install development dependencies
Part of the deployment of Rodan Client is the installation of build dependencies. These are declared in the `devDependencies` section of `package.json`. When `npm install` is run from the root repository directory (i.e. `rodan-client`), npm downloads and installs each of the development dependencies in `rodan-client/node_modules`.
```
user@computer:~$ cd rodan-client
user@computer:~/rodan-client$ npm install
```

_Note: A list of all development dependencies and their purpose can be found [here](Dependencies)._

### 5. Install application dependencies.
The application dependencies are JavaScript applications that Rodan Client requires when running in a browser. These are managed and installed by [jspm](http://jspm.io/). jspm was installed as a local development dependency in the previous step.

The binaries for locally-install Node.js applications, such as jspm, are located in `rodan-client/node_modules/.bin/`. 

```
user@computer:~/rodan-client$ ./node_modules/.bin/jspm install -y
```

The above command will:
* create a directory `rodan-client/web`
* create a file `rodan-client/web/config.js`
* download and install the application dependencies to `rodan-client/web/libs/`.

What jspm is doing is creating a web application directory (i.e. `web`) where the application will reside.

_Note: A list of all application dependencies and their purpose can be found [here](Dependencies)._

### 5. Configure
Rodan Client requires very little configuration to get started. Only two files need to be managed:

* `rodan-client/configuration.json`
* `rodan-client/js/Plugins.js`.

When Rodan Client is cloned, these files do not yet exist. Instead, there is:

* `rodan-client/configuration.json.example`
* `rodan-client/js/Plugins.js.example`.

First, we need to copy these files without the `.example` extension.

```
user@computer:~/rodan-client$ cp configuration.json.example configuration.json
user@computer:~/rodan-client$ cp js/Plugins.js.example Plugins.js
```

Next, we need make small edits to each.

##### `configuration.json`


##### `js/Plugins.js`


### 6. Deploy.