Welcome to the coderspace wiki!

This open source project is intended to provide hands on experience developing and maintaining software. While at the same time building an app for the benefit of this community. Our goal as a community is to develop an open and inclusive space where developers can gather and interact with each other virtually. Whether it be through interactive realtime features or tools.

- This project will make use of a monorepo, all applications and apis will live within this repo. Visit [NxDev](https://nx.dev/l/n/core-concepts/why-monorepos) to learn more about the benefits of a monorepo.
- This project was created using the following steps.
1. Install [nvm](https://github.com/nvm-sh/nvm)
2. `nvm install 16.13.0`
3. `nvm use 16.13.0`
4. `npm install -g nx`
5. `npx create-nx-workspace@latest` [Read More @ NxDev](https://nx.dev/l/a/tutorial/01-create-application)
6. `cd coderspace`
7. `npm install -D @nrwl/angular` [Read More @ NxDev](https://nx.dev/l/a/angular/overview#adding-the-angular-plugin)
8. `npm install -D webpack`
9. `nx g @nrwl/angular:application main`
10. `nx run main:serve`