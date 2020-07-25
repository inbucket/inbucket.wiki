# Development Quickstart

You will need a working Go and Node.js environment.  Installing [Swaks](http://www.jetmore.org/john/code/swaks/) is recommended to generate test mail.

_Note:_ While it is possible to develop on Windows, Linux or Mac OS is required to use most of our helper scripts.

## Initial build

Checkout the source, and switch to the development branch:

```sh
git clone https://github.com/inbucket/inbucket.git
cd inbucket
git checkout develop
```

Build the backend (will fetch Go dependencies):

```sh
make
```

Install JavaScript dependencies and build the web UI:

```sh
cd ui
npm i
npm run build
```

Verify Inbucket starts and that the web UI loads:

```sh
cd ..
./inbucket
```

You should see a handful of `INF` log lines but no errors.  Point your web browser at http://127.0.0.1:9000/ then select the Status tab.  If everything loaded, then congratulations, you have a locally compiled build running!

As we did not pass any specific configuration options to Inbucket, it is using memory storage (instead of files on disk), and will be empty each time we restart the `inbucket` process.  Let's look at a better workflow...

# Backend development

## Terminal 1

From the root `inbucket` directory, run make to clean, test and compile the backend.  Then it with reasonable development configuration:

```sh
make
etc/dev-start.sh
```

_Note:_ The dev script will abort if the web UI index.html file is not found.

This will launch Inbucket with a development friendly configuration with debug logging and storing mail in /tmp/inbucket.  The retention period is reduced to 3 hours to encourage you to send in fresh mail periodically.

Point your web browser at http://0.0.0.0:9000/ then select the Monitor tab.

## Terminal 2

Send some test messages (requires Swaks to be installed):

```sh
etc/swaks-tests/run-tests.sh
```

You should see the emails listed in your web browser, as well as a bunch of Inbucket debug logging in Terminal 1.

After you make changes to the backend, kill the inbucket process and repeat the steps above to test it.

_Note:_ The integration tests start an Inbucket server using the default ports.  The test will fail if you already have an Inbucket (or another) process holding those ports.

# Frontend development

Frontend development still requires a running backend, so follow the _Terminal 1_ steps in the backend section before proceeding.

## Terminal 3

Build & launch the frontend in development mode:

```sh
cd ui
npm run dev
```

If your browser does not open automatically, visit http://0.0.0.0:3000/ and select the Monitor tab.  Follow the steps for _Terminal 2_ in the backend section to send some messages into Inbucket and confirm they appear in your browser.

The development server features hot code loading, so most changes you make to the Elm code will not require a browser refresh to be visible.

# Docker container build

Build the container from the root `inbucket` directory:

```sh
docker build . -t inbucket/inbucket:latest
```

The `Dockerfile` uses a multi-stage build, the first container installs all the Go and Elm dependencies and builds Inbucket.  The output of the build is then copied to a minimal container.

To test the docker container locally, you can use our helper script:

```sh
etc/docker/docker-run.sh
```

which is equivalent to the following docker command:

```sh
docker run -p 9000:9000 -p 2500:2500 -p 1100:1100 \
  -v /tmp/inbucket/config:/config \
  -v /tmp/inbucket/storage:/storage \
  inbucket/inbucket
```

This forwards the default HTTP (9000), SMTP (2500) and POP3 (1100) ports into the container, and maps the storage volumes into `/tmp/inbucket`.  Using the same default ports means you can still run `etc/swaks-tests/run-tests.sh` to populate it with email.

_Note:_ the log output from the Docker container defaults to a more verbose JSON format, this is intentional.