### Environment
The following are instructions for installing Rodan Client on a Linux environment. For Windows or Mac the steps should be relatively similar except for commands such as `git` or `npm`.

For the instructions below, we'll assume that you are `user` logged on `computer` and working in your `~` (home) directory.

### 1. Install Node.js
Rodan Client uses [Node.js](https://nodejs.org/en/) for many of its dependencies. Installation instructions for various platforms can be found [here](https://nodejs.org/en/download/package-manager/).

### 2. Install latest version of npm
[npm](https://www.npmjs.com/) is a package manager for JavaScript. When Node.js is installed, npm is also installed, but not necessarily the latest version. It is recommended that you install version 3.8.2 or later. Instructions for updating npm can be found [here](https://docs.npmjs.com/getting-started/installing-node).

### 3. Clone the repository
```
user@computer:~$ git clone https://github.com/DDMAL/rodan-client.git
```

### Install development dependencies
Part of the deployment of Rodan Client is the installation of build dependencies. These are declared in the `devDependencies` section of `package.json`. When `npm install` is run from the root repository directory (i.e. `rodan-client`), `npm` downloads and installs each of the development dependencies in `rodan-client/node_modules`.
```
user@computer:~$ cd rodan-client
user@computer:~/rodan-client$ npm install
```

_Note: A list of all development dependencies and their purpose can be found [here](Dependencies)._

### 4. Install application dependencies.


### 5. Configure.
### 6. Deploy.