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

