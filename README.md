<a name="overview"></a>
<img src="docs/readme-hero.svg" width="100%" alt="Sahil Ali · Developer portfolio · React · Convex · Vite">

<p align="center"><a href="https://sahil-ali-java-portfolio.compassionatehorn32.chatgpt.site"><strong>Portfolio ↗</strong></a> &nbsp; ✦ &nbsp; <a href="https://www.linkedin.com/in/sahilansari0002/"><strong>LinkedIn ↗</strong></a></p>

**Sahil Ali** · A career portfolio places technical skills alongside work experience, volunteering and personal projects.

| Explore | What to look for |
| :--- | :--- |
| [`App.tsx`](src/App.tsx) | Explore how sections fit together. |
| [`WorkExperience.tsx`](src/components/WorkExperience.tsx) | Find the experience timeline. |
| [`schema.ts`](convex/schema.ts) | Check the backend schema. |

## Run locally

```sh
git clone https://github.com/sahilansari0002/Sahil_Full_Stack_Java.git
cd Sahil_Full_Stack_Java
npm install
npm run dev
```

Open the local URL printed by the development server. Use `npm run build` for a production build.

<details>
<summary><strong>Original project notes</strong></summary>

# Sahil Ali - 3D Portfolio Website
  
This is a project built with [Chef](https://chef.convex.dev) using [Convex](https://convex.dev) as its backend.
 You can find docs about Chef with useful information like how to deploy to production [here](https://docs.convex.dev/chef).
  
This project is connected to the Convex deployment named [`cheery-alpaca-566`](https://dashboard.convex.dev/d/cheery-alpaca-566).
  
## Project structure
  
The frontend code is in the `app` directory and is built with [Vite](https://vitejs.dev/).
  
The backend code is in the `convex` directory.
  
`npm run dev` will start the frontend and backend servers.

## App authentication

Chef apps use [Convex Auth](https://auth.convex.dev/) with Anonymous auth for easy sign in. You may wish to change this before deploying your app.

## Developing and deploying your app

Check out the [Convex docs](https://docs.convex.dev/) for more information on how to develop with Convex.
* If you're new to Convex, the [Overview](https://docs.convex.dev/understanding/) is a good place to start
* Check out the [Hosting and Deployment](https://docs.convex.dev/production/) docs for how to deploy your app
* Read the [Best Practices](https://docs.convex.dev/understanding/best-practices/) guide for tips on how to improve you app further

## HTTP API

User-defined http routes are defined in the `convex/router.ts` file. We split these routes into a separate file from `convex/http.ts` to allow us to prevent the LLM from modifying the authentication routes.

</details>

<a href="https://www.linkedin.com/in/sahilansari0002/"><img src="docs/readme-connect.svg" width="100%" alt="Connect with Sahil Ali on LinkedIn"></a>
