Now that we have an image built and in our ACR repository, we can shift gears to getting this running in our AKS instance.

Starting at [line 51](https://github.com/rpecor/nodeHubAz/blob/dc0c44e2c562d02eee1ac12c647646e5c4c65b95/.github/workflows/docker.yml#L51) we kick things off by initiating our connection to the AKS instance. 

```
      - uses: azure/aks-set-context@v1
        with:
          creds: '${{ secrets.AZURE_CREDENTIALS }}'
          cluster-name: ${{ env.CLUSTER_NAME }}
          resource-group: ${{ env.CLUSTER_RESOURCE_GROUP }}
```
In this case we are using another Azure action. It takes in a few parameters-- two are self explanatory, but for the AZURE_CREDENTIALS I had to take some time to read the [documentation](https://github.com/Azure/aks-set-context). It requires a service principle, no biggie, so I created one and saved the JSON as a secret for use in the step. My point by elaborating the search process here is that each "uses" custom action has a source repository with documentation, you will need to understand what exactly the action expects to use them appropriately.

Moving on:
```
     - run: |
          kubectl create namespace ${{ env.NAMESPACE }} --dry-run -o json | kubectl apply -f -
```
This is not a lesson in kubectl, but as you can see we are now authenticated and can use "run" as a step to perform commands, in this case we are creating the namespace that will be used for all of our kubernetes resources.

Next up is to create our image pull secret in the Kubernetes cluster. This allows us to pull images from our Container Registry. Luckily, there is an action I took advantage of which makes the process easy. The step looks like: 
```
      - uses: azure/k8s-create-secret@v1
        with:
          container-registry-url: ${{ env.REGISTRY_NAME }}.azurecr.io
          container-registry-username: ${{ secrets.REGISTRY_USERNAME }}
          container-registry-password: ${{ secrets.REGISTRY_PASSWORD }}
          secret-name: ${{ env.SECRET }}
          namespace: ${{ env.NAMESPACE }}
          force: true
```
You'll see were are using the previously created secrets and our shared environment variables to keep naming consistent. I am forcing this secret to update each time, which isn't really necessary. Once this step completes successfully you'll be ready to pull your image from ACR.

Now that we are prepped with a namespace and pull secret, we can deploy our image. The final step starts at line 70 and requires a number of parameters. Most importantly the [manifest files](https://github.com/rpecor/nodeHubAz/tree/main/manifests), which describe our deployment and service in Kubernetes.
```
     - uses: azure/k8s-deploy@v1
        with:
          manifests: |
            manifests/deployment.yml
            manifests/service.yml
          images: |
            ${{ env.REGISTRY_NAME }}.azurecr.io/${{ env.APP_NAME }}:${{ github.sha }}
          imagepullsecrets: |
            ${{ env.SECRET }}
          namespace: ${{ env.NAMESPACE }}

```
There are lots of [inputs](https://github.com/Azure/k8s-deploy#action-inputs) for this action. I am simply using what is required. A cool additional feature is that you can define a deployment strategy and traffic splits with only a few additional lines. In many workflows or deployments, you'll need to do more complicated deployment and services manifests. I plan on implementing the Azure/k8s-bake action here instead of deploying hardcoded files. 

After this step completes you'll have the image deployed. You can check the pods in your cluster and see it running:
`kubectl get pods -n nodehubinit`

I can also visit my hello world site at the external IP from my service. Grab that address:
`kubectl get service -n nodehubinit`

### That just about wraps it up. As you can see, it's pretty simple and quick to get things rolling. I'll try to put together another page with some infrastructure related information to tie it all together.