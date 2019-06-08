We want to reduce the amount of decisions that a developer has to make when building a product. We'll offer sane defaults, convention over configuration, and tooling.



## Building the backend

* 🗄Recommend Netlify's lambda functions, but support all platforms: AWS, Azure, and Google Cloud functions.
* 🔨A local development server.
* 📦Recommend GraphQL and `nexus-prisma`
* Solution to self-host on an environment that isn't serverless (probably just our dev-server with some performance tweaks.)

## Building the frontend

* Document and provide generators that help people build components:
  * directory name components
  * styled-components
  * components/ sub components.
* Ability to create pages and routes and mark those which can be preloaded. Each page is code-split and is a separate bundle.
* Make it super easy to chat with the GraphQL backend: Loading and error handling.
* Handling authentication.


## Other

* Should we use TypeScript?