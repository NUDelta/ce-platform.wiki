# Quick Reference
 * URL: [https://yo-star.xyz](https://yo-star.xyz)
 * IP Address: 104.131.189.78

# Deployment Tech
Our primary deployment tool is [mupx](https://github.com/arunoda/meteor-up/tree/mupx). `mupx` bundles up Meteor apps into normal, better performance node apps (e.g. removing unnecessary overhead like file watching) and deploys that to a server of your choice inside a [Docker](https://www.docker.com/) instance. This configuration is controlled through a `mup.json` file in the root of the project directory.

DigitalOcean manages the machine our app is hosted on. 

## Deviations from the Standard

`mupx` is forked for GraphicsMagick

# Setup for Newbies