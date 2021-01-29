## Express Web App
Express is a great, lightweight web application framework. I love how simple it is to get going with Node and NPM so I use it as the basis for lots of my quick demos and personal projects.

In this example you can see I am [serving](https://github.com/rpecor/nodeHubAz/blob/dc0c44e2c562d02eee1ac12c647646e5c4c65b95/server.js#L6) a simple HTML file-- the purpose of this is that it will allow me to quickly make changes, as a developer might, and showcase the CI/CD process built around the application in real time.

I wont go into much detail on how NPM or Express work as a whole, but the [Dockerfile](https://github.com/rpecor/nodeHubAz/blob/main/Dockerfile) is the most important part for building CI/CD ready applications and serves as a good descriptor of how the app runs.

## Setting up Actions with a Workflow

Github Actions are YAML based and each YAML file represents a different workflow. In this example we are only using one workflow, but multiple could be used. You can create an action via the UI Action tab and it will add it to your repo. See my (poorly named) workflow [here](https://github.com/rpecor/nodeHubAz/blob/main/.github/workflows/docker.yml). You'll see how specific Actions are used in steps when we get to my examples, but its important to know that there is an entire [marketplace](https://github.com/marketplace?type=actions) of pre-built actions that you can use in your workflows. They are quite handy! 

In a real world scenario with multiple developers, frequent code changes, and testing, you wouldn't have all CI/CD processes in a single workflow. It is a future consideration of mine to build out a workflow and branching strategy that would be more realistic. For now, lets get something deployed. 😄 

On to the fun stuff. [Here](https://github.com/rpecor/nodeHubAz/wiki/Building-and-Shipping-to-ACR) we will begin to explore how to build and ship an image using Github Actions.

