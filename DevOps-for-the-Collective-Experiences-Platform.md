Last updated by Kevin: 6/2016.

# Quick Reference
 * URL: [https://yo-star.xyz](https://yo-star.xyz)
 * IP Address: 104.131.189.78

# Deployment Tech
Our primary deployment tool is [mupx](https://github.com/arunoda/meteor-up/tree/mupx). `mupx` bundles up Meteor apps into normal, better performance node apps (e.g. removing unnecessary overhead like file watching) and deploys that to a server of your choice inside a [Docker](https://www.docker.com/) instance. This configuration is controlled through a `mup.json` file in the root of the project directory.

Digital Ocean manages the machine our app is hosted on. If you need to manage the machine settings, you can log into the Digital Ocean control panel with the DTR credentials (ping Haoqi on Slack). Otherwise, you can SSH in with `ssh root@104.131.189.78` once your SSH key has been added to the machine (see below for how to do that; you have to do this).

Kevin currently owns the `yo-star.xyz` domain name that the site's deployed at. We don't have a clear DTR policy or shared account for domain names yet (as of 6/2016), so feel free to do whatever. Ping Kevin on Slack if you need to change the records for some reason.

## Deviations from the Standard
The collective experiences platform uses GraphicsMagick on the server to create thumbnails and attach metadata to the images (`imports/api/images/images.js`). In order for this work, you need to have GraphicsMagick or ImageMagick installed on the machines running the server.

For your local machine, you can just go download either of those pretty easily. If you're on a Mac and have [Homebrew](http://brew.sh/) (you really should if you don't) you can `brew install graphicsmagick`. Ubuntu users can `apt-get install graphicsmagick`. Not sure about Windows. Take a look at the logs as the server is starting up (e.g. should indicate if it could find the GraphicsMagick binary) and upload an image to test.

For production, this means we'll have to install GraphicsMagick in the Docker image. Unfortunately, `mupx` by default doesn't have options for configuring your what Docker image you want to use, so we had to create and fork the repo. Usually, you'd installed `mupx` via `npm i -g mupx`, but you should instead do `npm i -g https://github.com/aspin/meteor-up/tarball/v2.0.0` for the custom deployer. If you're curious, the difference is in `templates/linux/start.sh`, for the lines indicating what Docker image to pull (Docker has a Github like hub that you can specify `username/name` to ref an image).

In the future, we'd ideally like to move to the version of `mup` in [development by kadirahq](https://github.com/kadirahq/meteor-up), but it's still somewhat in progress. (The last time Kevin tried this it didn't really work.) This isn't particularly high priority unless something in the deployment workflow breaks.

# Setup for Newbies

## Adding SSH Keys
Refer to this: https://www.digitalocean.com/community/tutorials/how-to-use-ssh-keys-with-digitalocean-droplets.

## mup.json setup

# Deploying
You should be able to just deploy via `mupx deploy`. Consult the [mupx documentation](https://github.com/arunoda/meteor-up/tree/mupx) for more info on these commands (e.g. `start`, `stop`, `reconfig`, etc.). Of particular note is `mupx logs`: the `-f` command tails the logs (e.g. lets you just observe it as it grows) and the `--tail=[n]` to retrieve the last n lines.

# Resources
 * stable `mupx` version: https://github.com/arunoda/meteor-up/tree/mupx
 * forked `mupx`: https://github.com/aspin/meteor-up/tree/mupx
 * kadirahq in development `mup`: https://github.com/kadirahq/meteor-up
 * forked Docker image: https://hub.docker.com/r/aspin/ce-platform/

## SSL?
