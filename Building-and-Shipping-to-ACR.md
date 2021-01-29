I considered using Github Container Registry, but for our purposes using Azure Container Registry seemed more in line with what a customer may want. It also gives much more control over just about everything. It could represent a cost savings however, so looking into it more will be a future consideration.

The meat of this section begins at [line 38](https://github.com/rpecor/nodeHubAz/blob/main/.github/workflows/docker.yml#L38) and extends 11 lines.

The first line is the most important as far as Actions go. The uses key signals that you will be using a custom Github Action, in this case azure/docker-login@v1. 

`      - uses: azure/docker-login@v1
`

These custom actions are maintained elsewhere and can be impeded in your actions to make certain events more streamlined. This particular action is used to connect to Azure Container Registry. Quite useful for us! It takes only a couple parameters and then the action takes care of initiating the connection.

Moving on, lets inspect the parameters:

```with:
          login-server: ${{ env.REGISTRY_NAME }}.azurecr.io
          username: ${{ secrets.REGISTRY_USERNAME }} 
          password: ${{ secrets.REGISTRY_PASSWORD }}
```

These are used in the custom action-- but where do they come from? In the settings tab of a repository, there is a secrets section where you can add an encrypted secret to the repository. See [here](https://docs.github.com/en/actions/reference/encrypted-secrets#creating-encrypted-secrets-for-a-repository) for an example. I am using basic repository secrets for this exercise. To reference the secret in your actions, you use the fun syntax as seen above: `${{ secrets.REGISTRY_PASSWORD }}`