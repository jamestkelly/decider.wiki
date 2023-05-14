**Decider** is a progressive web application (PWA) for helping individuals and teams to come to a consensus on decisions, sharing complaints and suggestions, and creating events. This wiki is designed to help onboard developers and share designs.

# Table of Contents

- [Introduction](https://github.com/jamestkelly/decider/wiki/Introduction)
- [Architecture](https://github.com/jamestkelly/decider/wiki/Architecture)
- [Design](https://github.com/jamestkelly/decider/wiki/Design)
  - [Front-End](https://github.com/jamestkelly/decider/wiki/Design#front-end)
  - [Back-End](https://github.com/jamestkelly/decider/wiki/Design#back-end)
- [Testing](https://github.com/jamestkelly/decider/wiki/Testing)
- [Deployment](https://github.com/jamestkelly/decider/wiki/Deployment)

# Getting Started

## Prerequisites

**Decider** is a React Typescript application that utilises a Golang API server. As such, for local development; it is assumed that the following are installed in your development environment:

- `Node.js`: `^v18.0.0`
- `Go`: `^v1.20.3`

## Installation

In the event you don't have the prerequisites installed, please refer to the following links.

- [Node.js](https://nodejs.org/en)
- [Go.dev](https://go.dev/)
- [Docker](https://www.docker.com/)
  - Note: On MacOS devices, I personally recommend using [Orbstack](https://orbstack.dev/) as an alternative to Docker desktop.

From there, you can follow the steps below to run the application on your local machine.

1. Generate application credentials on [Firebase](https://firebase.google.com/) and note them down. You'll require both the Admin SDK credentials and the standard Firebase credentials.
2. Copy the template `.env.template` and `firebaseCredentials.template.json` files to the same location (without the `.template` part).

```sh
# From the root of the repository
cd client && cp .env.template .env && cd ../
cd api && cp .env.template .env && cp firebaseCredentials.template.json firebaseCredentials.json && cd ../
```

3. Populate the environment files with relevant keys and details.
4. Navigate to the `client` directory and install the `npm` packages.

```sh
cd client
npm install
```

5. Navigate to the `api` directory and install the `Go` packages.

```sh
cd api
go install
```

Once you have finished the steps above, you should be fine to run the application and API locally as per the instructions in the [Usage](#usage) section.

# Usage

1. Navigate to the `client` directory and run the client application.

```sh
cd client
npm start
```

2. Navigate to the `api` directory and run the API server.

```sh
cd api
go run main.go
```

TODO:
- Add docker execution steps.
