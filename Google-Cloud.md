## Downloading and Installing the Cloud SDK

[https://cloud.google.com/sdk/downloads](https://cloud.google.com/sdk/downloads)

[[https://github.com/DerekSeverson/severson-kubernetes-intro/blob/master/docs/images/install_gcloud.png]]

## Regions and Zones 

You're asked during `gcloud init` what zone to set as default. I picked **us-central1-b** (Council Bluffs, Iowa with 32-core Haswell processors). 

[https://cloud.google.com/compute/docs/zones](https://cloud.google.com/compute/docs/zones)

## Where to install

I installed google-cloud-sdk in a hidden folder `~/.google-cloud-sdk` in my user root directory.  By default they suggest `~/` or for me `/Users/Severson` which I didn't want to do.  It will update your `$PATH` variable by updating your terminal profile file `~/.profile` with the appropriate executables.  

## gcloud init

Make sure you run `gcloud init` _within the root of your project!_  It'll ask you what region/zone your want to push to (see **Region and Zones** section above).  

They also ask if you want to use Google's source hosting. I picked 'no' due to using github right now. 

## Setup kubectrl

https://cloud.google.com/container-engine/docs/before-you-begin#optional_set_gcloud_defaults