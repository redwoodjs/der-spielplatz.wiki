We want to reduce the amount of decisions that a developer has to make when building a product. We'll offer sane defaults, convention over configuration, and tooling.



## Building the backend

* 🗄Recommend serverless lambda functions, but support all platforms: Netlify, AWS, Google Cloud functions
* 🔨A local development server that matches the experience you'll get with Netlify's Lambda functions. A single file is a mapped to a route, and has a handler.
* 📦Recommend GraphQL and `nexus-prisma`
* Co-opt serverless SDK for deploying lambda functions
* Solution to self-host on an environment that isn't serverless (probably just our dev-server with some performance tweaks.)
* Middleware
* Exception logging?

## Building the frontend

* Document and provide generators that help people build components:
  * directory name components
  * styled-components
  * components/ sub components.
* Could we recommend `gatsby` and offer conventions on top of that?
* Ability to create pages and routes and mark those which can be preloaded. Each page is code-split and is a separate bundle.
* Make it super easy to chat with the GraphQL backend: Loading and error handling.
* Handling authentication.


## Questions

* Should we use TypeScript?