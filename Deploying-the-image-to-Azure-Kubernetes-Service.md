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
This is not a lesson in kubectl, but as you can see we are now authenticated and can use "run" as a step to perform commands.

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

Now that we are prepped with a namespace and pull secret, we can deploy our image. The final step starts at line 70 and requires a number of parameters. Most importantly the manifest files, which describe our deployment and service in Kubernetes.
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