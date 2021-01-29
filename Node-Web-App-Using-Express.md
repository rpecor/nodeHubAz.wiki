Express is a great, lightweight web application framework. I love how simple it is to get going with Node and NPM so I use it as the basis for lots of my quick demos and personal projects.

In this example you can see I am [serving](https://github.com/rpecor/nodeHubAz/blob/dc0c44e2c562d02eee1ac12c647646e5c4c65b95/server.js#L6) a simple HTML file-- the purpose of this is that it will allow me to quickly make changes, as a developer might, and showcase the CI/CD process built around the application in real time.

I wont go into much detail on how NPM or Express work as a whole, but the [Dockerfile](https://github.com/rpecor/nodeHubAz/blob/main/Dockerfile) is the most important part for building CI/CD ready applications and serves as a good descriptor of how the app runs.

Now, on to the fun stuff. On [this page](https://github.com/rpecor/nodeHubAz/wiki/Building-and-Shipping-to-ACR) we will explore building and shipping this image using Github Actions.

