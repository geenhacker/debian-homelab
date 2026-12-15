# Debian-homelab
This repository contains the infrastructure code for a Debian homelab and the explanations on how to set one up. This project / repository aims to let users reclaim a little more control over their digital life and data, by means of self-hosting a privacy respecting server.

This means that certain server-side applications and processes will be configured to a heightened security level. Combine that with the use of anonymizing software and it won't be as easy for an adversary to know what you're running on the machine.

## Repository layout
In this repository, the ```/setup/``` folder contains all explanations to get a fresh hardware setup up and running, assuming you have a spare laptop or pc you can convert into a debian server.

The ```/scripts/``` folder contains the automated scripts that configure the system for you and take care of repetitive server administration tasks.

If any new folders need to be added, they will appear in this list together with an explanation of what they're for.

## Integrating this repository in your own server
You could either fork this repository or clone it directly and locally edit the config files so that these scripts suit your system. There is a document in the ```/setup/``` folder that explain how you can automatically set git to pull on a scheduled basis. This means you can control your server by modifying certain scripts inside your own repository, which will automatically be pulled (or installed) by git every so often so the scripts are up to date.

Some scripts will assume the existence of a ```.env``` directory. This directory is not present in the Git history, because this directory will contain important secrets, like SSH keys for example, that will compromise your security if they are publicly available.
