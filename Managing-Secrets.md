Secrets are centrally managed in [**Infisical**](https://infisical.com/), and is automatically synced with Fly apps and Github Actions.

The Infisical login is under the AUCC project account, and secrets should be managed by the Project Leads.

## Local Development

To gain access to environment variables for local development, ensure that you first have the **Infisical CLI** installed. If not, you can install it [here](https://infisical.com/docs/cli/overview).

Make sure that you have been added to the AUCC team on Infisicial. If not, or if you are unsure, reach out to one of the project leads and ask to be added.

Once you have set up the Infisicial CLI with the AUCC project, you can access environment variables using either of the following commands:

```bash
# To inject environment variables into an application
infisical run -- npm run dev
```
```bash
# Alternatively, you can generate a local .env file with
infisical export > .env
```
*note: if you use this approach, you may need to periodically run the command to update the `.env` with the latest variables*


## Other Environments
Infisical is configured to automatically sync secrets with the `aucc-staging` and `aucc-production` apps using it's native integration feature.

We also use Infisical in GitHub Actions to populate secrets into the action's environment, using the [Infisical/secrets-action](https://github.com/Infisical/secrets-action/tree/v1.0.9/) action, which is authenticated from a `INFISICAL_CLIENT_ID` and `INFISICAL_CLIENT_SECRET` provided by the GitHubs Actions machine identity using the universal auth option.