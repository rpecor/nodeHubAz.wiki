## Build and Deploy a Node Web app to Azure Kubernetes Service using Github Actions

The goal of this exercise was to proof out deploying a simple web app to AKS using Github Actions, which some see as a near competitor with Azure Devops. I was curious to compare the two, but also curious to compare how Github Actions works as opposed to Gitlab which I see as a more direct competitor. Since Microsoft now owns Github-- it feels appropriate for us to have and continue building these skills!

I'll walk through the action in three parts, [the app itself](https://github.com/rpecor/nodeHubAz/wiki/Node-Web-App-Using-Express), building and shipping to ACR and then deploying to AKS.