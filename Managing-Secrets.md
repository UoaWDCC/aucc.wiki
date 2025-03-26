Secrets are centrally managed in [**Infisical**](https://infisical.com/), and is automatically synced with Fly apps and Github Actions.

## Local Development

To gain access to environment variables for local development, ensure that you first have the **Infisical CLI** installed. If not, you can install it [here](https://infisical.com/docs/cli/overview).

Make sure that you have been added to the AUCC team on Infisicial. If not, or if you are unsure, reach out to one of the project leads and ask to be added.

Once you have set up the Infisicial CLI with the AUCC project, you can access environment variables using either of the following commands:

To inject environment variables into an application
```bash
infisical run -- npm run dev
```
alternatively, you can generate an env file with
```
infisical export > .env
```
*note: if you use this approach, you may need to periodically run the command to refresh the `.env` file to update it with the latest variables*