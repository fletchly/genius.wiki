# Choosing a hosting strategy
Because genius consumes the [Ollama chat API](https://docs.ollama.com/api/introduction) under the hood, you have options when it comes to hosting your Ollama instance. In most cases, you have two main choices:
- Host on ollama.com (recommended)
- Self-host

Hosting on ollama.com is recommended in most use cases as it is free of charge and has generous usage limits even at the free tier. For most situations, cloud hosting is the best fit. 

Self hosting Ollama, especially on the same machine as the Minecraft server, is risky because it can be very resource-intensive depending on the model used. Unless you have dedicated infrastructure, cloud hosting is usually the way to go.

# Setting up hosting

## Cloud (ollama.com)
1. Navigate to [https://ollama.com/](https://ollama.com/) and sign in/create an account
2. Navigate to your [Profile > Settings > Keys](https://ollama.com/settings/keys)
3. Select "Add API Key" and enter a name for your key
4. Copy the key and store it somewhere safe
5. Locate your server's `plugins` directory and edit `Genius/config.yml`
6. Set the `ollama.baseUrl` property in `config.yml` to `https://ollama.com/`
7. Set the `ollama.apiKey` property in `config.yml` to the API key that your generated in step 4
9. *(optional)* Set the `ollama.model` property to one of Ollama's supported [cloud models](https://docs.ollama.com/cloud#cloud-models). This is set to `deepseek-v3.1:671b` by default, which is already a cloud model
8. Restart your server (if running) to apply configuration changes.

## Self-hosted
1. Follow the instructions on [ollama.com](https://docs.ollama.com/quickstart) to install and set up Ollama on your machine
2. Locate your server's `plugins` directory and edit `Genius/config.yml`
3. Verify that `ollama.baseUrl` in `config.yml` matches the URL that your Ollama instance is listening on.
3. Set the `ollama.model` property in `config.yml` to the model you would like Genius to use.
4. Restart your server (if running) to apply configuration changes.


**Important**: Genius does not automatically pull models. To use a model on a self-hosted Ollama instance, you will need to first pull it yourself.