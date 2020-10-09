cloud.ibm.com/...

Overview
This starter kit provides a pre-configured Node-RED application, including a Cloudant service to store the application flow configuration. Add services, generate and download the code, use the IBM Cloud Developer Tools CLI to run and debug locally, then deploy to Cloud Foundry or a DevOps Pipeline.

This starter kit will help you

Generate an application with Node-RED
Generate an application with files for deploying to Cloud Foundry or a DevOps Pipeline
Connect to provisioned services
What's included?
iconCloudantView docs
Free to startView pricing



Getting started quickly

Configuring your app
To connect services and DevOps toolchains to your app:

Use the Services card to connect a service to your app. Select an existing service instance, or create a new one. Learn more.
If you want to view the code before your app is deployed, click Download code to obtain the .zip file.
Click Deploy your app in the Deployment Automation card to select the deployment target and configure the Continuous Delivery service. The deployment begins automatically.
After the deployment begins, you can view the status of the deployment, modify your app, view your repo, or view the app's URL.
If you make any changes to your app, be sure to deploy it again.
Building, running, and deploying your app locally
To build and run your app locally:

Run the ibmcloud dev code <APPNAME> command from the IBM Cloud CLI. Learn more.
Run the following commands in a local development container from the app directory:

ibmcloud dev build

ibmcloud dev run

ibmcloud dev deploy



Service Created using Catlog-> Software-> Developer Tools -> 
Starter Kits -> IBM Kubernetes Service -> Red Hat OpenShift


This actually creates an app.
Connect existing services i.e. VisualRecognition. CloudObjectStorage, TextToSpeech.

May rename the app appropriately .i.e. CaptionIt.

