We want to reduce the amount of decisions that a developer has to make by offering them a bunch of sane defaults, convention over configuration, and tooling. 

## Building the backend

* 🗄Recommend serverless lambda functions, but support all platforms: Netlify, AWS, Google Cloud functions
* 🔨A local development server that matches the experience you'll get with Netlify's Lambda functions. A single file is a mapped to a route, and has a handler.
* 📦Recommend GraphQL and `nexus-prisma`
* Should we use TypeScript?
* Co-opt serverless SDK for deploying lambda functions
* Solution to self-host on an environment that isn't serverless (probably just our dev-server with some performance tweaks.)
* Middleware

## Building the frontend

* Document and provide generators to help people build components.
* Should we recommend `gatsby` and offer conventions on top of that.
* Ability to create pages and routes, and mark which can be preloaded. Each page is a separate bundle.
* a11y
* Make it easy to chat with the GraphQL backend.



