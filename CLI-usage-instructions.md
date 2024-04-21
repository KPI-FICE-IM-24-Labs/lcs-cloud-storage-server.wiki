## 1. Installation

1. Clone the repository

```shell
$ git clone https://github.com/stbestichhh/lcs-cloud-storage-server.git 
```

2. Install dependencies

```shell
$ yarn install
```

#### Install as NPM package

```shell
$ npm i -g lcs-cloud-storage
```

## 2. Deployment

#### Start the server to production

* From cli

See [usage instructions](#how-to-use) to find out how to use cli

```shell
$ lcs [options] server|run [options]
```

* With installing dependencies

```shell
$ yarn build
$ yarn start:prod
```

* Without installing dependencies

```shell
$ docker build -t lcs-cloud-storage:0.0.1 .
$ docker run -p <port>:9110 lcs-cloud-storage:0.0.1
```

#### Start server locally

```shell
$ yarn start:dev
```

## 3. How to use

Usage: `lcs [options] [command]`

#### Options:

```
-V, --version    output version number
-l, --log        log every error to logfile
-h, --help       display help for command
```

#### Commands: 

```
config|cfg [options]    define a default config for the server
Options: 
--dhost <dhost>    define default server host
--dport <dport>    define default server port
--jwtkey <jwtkey>  define jwt key for signing login tokens
--dbname <dbname>  define name for signed up users database 
-h, --help         display help for command
 
server|run [options]    start the local cloud storage server
Options:
-p, --port <port>    tell server which port to use
-h, --host <host>    tell server which host to use
--help               display help for command

prune [options]    clear server data and delete it
Options:
-c, --config    clear server config
-s, --storage   clear server storage
-a, --all       clear all server data
```