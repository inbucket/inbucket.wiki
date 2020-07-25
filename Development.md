# Development

## Quickstart

You will need a working Go and Node.js environment.

### Initial build

Checkout the source, and switch to the development branch:

```sh
git clone https://github.com/inbucket/inbucket.git
git checkout develop
```

Build the web UI:

```sh
cd inbucket/ui
npm i
npm run build
```

Build the backend:

```sh
cd ..
make
```

Test Inbucket starts and the web UI loads:

```sh
./inbucket
```

You should see a handful of `INF` log lines.  Point your web browser at http://127.0.0.1:9000/ then select the Status tab.  If everything loaded, then congratulations, you have a locally compiled build running!

As we did not pass any specific configuration options to Inbucket, we are using memory storage (instead of files on disk), and it will be empty each time we restart the `inbucket` process.  Let's look at a better workflow...

## Backend development

### Terminal 1

From the root inbucket directory, compile and start inbucket with development config:

```sh
make
```