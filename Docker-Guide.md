# Quickstart

Run this to start a demo Danbooru instance:

```
curl -sSL https://raw.githubusercontent.com/danbooru/danbooru/master/bin/setup | sh
```

This will install [Docker Compose](https://docs.docker.com/compose/) and launch a Danbooru instance. When it's done, Danbooru will be running at http://localhost:3000/.

This is just a quick demo. Read the rest of this guide to learn how to run a full Danbooru instance.

# Preliminaries

This guide explains how to install and run Danbooru using [Docker](https://docs.docker.com/get-started/overview/). Using Docker is the recommended way to run Danbooru. It's possible to [install Danbooru manually](https://github.com/danbooru/danbooru/wiki/Manual-Installation-Guide), but manual installation is more difficult and not supported.

If you've never used Docker before, don't be put off. It's easier to learn Docker than to install and run Danbooru manually.

Before you get started, be aware that Danbooru is not designed to be used as a personal booru to manage your own image collection, or as an easy way to build your own booru. The Danbooru code is mainly designed to fit the needs of the Danbooru website, and the Danbooru Docker image is mainly for testing or development of the website. It's possible to use it to run your own booru, but it's not designed for this purpose, and you will need some programming skills if you plan to use it this way.

If you're just looking for an easy way to manage your own image collection, consider [Hydrus](https://github.com/hydrusnetwork/hydrus) instead.

If you need help, ask in the [#technical](https://discord.com/channels/310432830138089472/310846683376517121) channel on the [Danbooru Discord](https://discord.gg/danbooru), or in the [discussions area](https://github.com/danbooru/danbooru/discussions) on Github.

# Installation

First, download Danbooru's code:

```bash
git clone http://github.com/danbooru/danbooru
cd danbooru

```

Next, install Docker. The `bin/setup` script will try to do that automatically:

```bash
bin/setup
```

If that doesn't work, then you can try using Docker's install script:

```
curl -fsSL https://get.docker.com | sh
```

If that still doesn't work, or you don't want to use the install script, then follow Docker's [installation guide](https://docs.docker.com/get-docker/) to install Docker yourself. See the [Ubuntu](https://docs.docker.com/engine/install/ubuntu/) and [Windows](https://docs.docker.com/desktop/install/windows-install/) guides in particular.

To check that Docker is installed and working, try these commands:

```
sudo docker info
sudo docker version
sudo docker compose version
```

# Running Danbooru

There are two main ways to run Danbooru: in production mode, or in development mode. The difference between the two is that in development mode, you can edit the code and your changes will immediately take effect. In production mode, you have to rebuild the image and restart the container to make any changes to the code.

The downsides of development mode are that:

* It's not secure. Do not give others access to your development instance, or run it on a public-facing site. In development mode, it's possible for anyone with access to the instance to run code or login as any user.
* It's slower, since code and JS/CSS assets aren't cached.
* It's less stable, since it runs off the unstable `master` branch rather than the stable `production` branch.

In short: use production mode if you want to run a personal booru or a public-facing site. Use development mode **only** if you need to edit the code and **only** if it's not a public site.

## Production

To start Danbooru, do:

```
sudo docker compose up
```

Give it a few minutes to finish. When it's done, Danbooru will be running at http://localhost:3000/.

If you get any errors about missing config files, do this to create them:

```
touch .env.local config/danbooru_local_config.rb
```

When you're done, you can run this to shut down the instance and delete all the data:

```
sudo docker compose down --volumes
```

Next read the [Configuration](#configuration) section to learn how to configure your instance.

## Development

To start Danbooru in development mode, do:

```
bin/dev
```

Alternatively, you can do:

```
sudo docker compose -f docker-compose.dev.yaml up
```

`bin/dev` is just a shortcut for that command.


Give it a few minutes to finish. When it's done, Danbooru will be running at http://localhost:3000/.

When you're done, run this to shut down the instance and delete all the data:

```
bin/dev down --volumes
```

Next read the [Configuration](#configuration) section to learn how to configure your instance.

# Configuration

To configure your instance, edit the files `.env.local` or `config/danbooru_local_config.rb`.

Start by copying either `config/danbooru_default_config.rb` to `config/danbooru_local_config.rb`, or `.env` to `.env.local`, then edit the files as needed.

See `config/danbooru_default_config.rb` for the default settings.

After you change your config, restart your instance with `docker compose restart` or `bin/dev restart`.

# References

* https://docs.docker.com/get-docker/
* https://docs.docker.com/compose/install/