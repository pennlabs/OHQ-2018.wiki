# Background

Continuous Integration (CI), or building and testing the application on every deploy, is a given on new Penn Labs projects through integration with Travis CI. However, with OHQ, one design goal of the deploy infrastructure is to also have Continuous Deployment (CD), where "continuous integration, automated testing, and automated deployment capabilities allow software to be developed and deployed rapidly, reliably and repeatedly with minimal human intervention" [1]. To accomplish these goals, we need a low-cost infrastructure that we control that offers easy and immediate deploys straight from GitHub/Travis CI and from the command line if needed.

# Solution

Enter [Dokku](http://dokku.viewdocs.io/dokku/), a simple Docker/bash-based PaaS (Platform as a Service) similar to Heroku and other `git push` deploy systems. It's open source, runs on our servers, and has nearly all of Heroku's features and then some. Highlights include integration with LetsEncrypt for SSL, easy scaling, and zero-downtime deploys. There are other more complex solutions in this space, but we decided to choose Dokku due to the ease of use, simplicity, and nearly zero sysadmin maintenance needed. This also sufficiently covers our use-case as a deploy to Dokku is simply a `git push` away, triggering the herokuish build and deploy process automatically.

# Usage

Dokku is quite easy to use for the base case, which is deploying the system. For the initial setup, you must register your ssh key on the Dokku server, and add the Dokku server as a git remote.

    git remote add dokku dokku@apps.pennlabs.org:ohq

Then for a deploy, simply open your shell to the project directory, and `git push dokku master`. Note that this only pushes committed changes.

Other commands listed in the Dokku documentation can be ran either by ssh'ing into the dokku system directly, or more simply by using ssh.

    ssh -t dokku@apps.pennlabs.org [COMMAND]

You can alias this in your shell and ssh config so that you can just use `dokku [COMMAND]`, but is left as an exercise for the reader.

# Setup

## Server

A new DigitalOcean droplet was created for a universal Penn Labs Dokku instance, so it was relatively beefy (forgot exact specs, TODO). DigitalOcean offers a 1-click deploy for Dokku, which we used and then promptly upgraded to the latest version (v0.7.2).

Once on the server, I set up my SSH key and set up the virtualhost settings so that new apps are deployed to <app-name>.apps.pennlabs.org. Check out the domain DNS configuration for the exact settings used. I finished off the server setup with a quick deploy of a Heroku sample app, which worked right away 😌 

## App

First, I created the "app" on Dokku called `ohq`.

    dokku apps:create ohq

Then, I went back to my local machine in the git repository for OHQ and added Dokku as a git remote. I made the initial push to dokku, but it failed because it was not set up for Heroku/PaaS, a methodology known as the [12-factor app](https://12factor.net/).

First, I cleaned up the repo by updating the `.gitignore`, removing built JS/CSS bundles. Then, I added a production build and deploy commands to the `package.json` and created the `Procfile`, a file which defines what command will actually be run on the server [2]. I also moved many dependencies that are needed to build the app from `devDependencies` to `dependencies` so that the production server can build the entire app from scratch (just the git repository). At this point, I was now able to deploy to Dokku successfully from my local machine.

To set up automatic deploys from Travis, I created a deploy SSH key and encrypted it using Travis' CLI tool so that the key is not exposed. In the `before_install` step of building the app, Travis will unencrypt the key, which will be used to connect to the Dokku server. After all the tests pass, Travis will run the deploy script `deploy.sh`, which basically just adds Dokku as a remote and git pushes. This also required a couple small configuration changes to Travis, like disabling cleanup so the SSH key is not removed and adding `apps.pennlabs.org` as a known SSH host to get around the check.

See the [change comparison](https://github.com/pennlabs/OHQ/compare/582810cf782d5c3275f2501b6a13c688bd6463f6...e79b3aa92a76d2275cd7d5cdc064259c5a920c39) to view all the changes made to the app.

## Sources

[1] - https://about.gitlab.com/2016/08/05/continuous-integration-delivery-and-deployment-with-gitlab/  
[2] - https://devcenter.heroku.com/articles/procfile