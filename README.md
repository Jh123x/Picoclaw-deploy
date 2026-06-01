# Picoclaw deploy

This is a docker configuration to run on Coolify.

What this deployment includes
1. Web portal for configuration
2. Picoclaw runtime

## Deployment

### Coolify

1. Create a new project in Coolify
2. Select Public Repository
3. Select the server that you want to deploy on
4. Paste the repository URL: `https://github.com/Jh123x/Picoclaw-deploy`
5. Select `Docker Compose` as the build pack.
6. Click on continue
7. Generate domain and map it to `18800`
8. Start the server
9. Visit the domain you have set and you should be able to see the webpage.

### Docker compose

1. Clone this Repository
2. Run `docker compose -f docker-compose.yaml up -d`
3. Go to `http://localhost:18800` to view the webpage.
