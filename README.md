# Steps to reproduce the error


## Running locally to see the application working correctly

- Build the app: `npm install`
- Create the local sqlite db file: `cds deploy --to sqlite`
- Run the app locally: `cds watch`
- Open Browse application: `http://localhost:4004/#Books-display`
- Click on **Order** Action button and use the parameters ID = **321** and quantity = **1**
- If prompted for login, user is **Alice** with no password.
- Expected error message: `This error message is lost in HTML5 Repository environment.`


## Deploy the app to SAP BTP and HTML5 Repository to see the issue with the error message:

- Build the app: `npm install`
- Create the local sqlite db file: `cds deploy --to sqlite`
- Build the MTAR: `mbt build -t gen --mtar mta.tar`
- Login to Cloud Foundry `cf login --sso` then select your account, org and space.
- Effectively Deploy the application: `cf deploy gen/mta.tar`
- Wait for the deploy to finish.
- Open SAP BTP Cockpit and go to the subaccount.
- On the left menu, select HTML5 Applications
- Search for `case5browse` and click on the link.
- Login with **Default Identity Provider**.
- Click on **Order** Action button and use the parameters ID = **321** and quantity = **1**
- Error message is now: `Internal Server Error`


# Getting Started

Welcome to your new project.

It contains these folders and files, following our recommended project layout:

File or Folder | Purpose
---------|----------
`app/` | content for UI frontends goes here
`db/` | your domain models and data go here
`srv/` | your service models and code go here
`package.json` | project metadata and configuration
`readme.md` | this getting started guide


## Next Steps

- Open a new terminal and run `cds watch`
- (in VS Code simply choose _**Terminal** > Run Task > cds watch_)
- Start adding content, for example, a [db/schema.cds](db/schema.cds).


## Learn More

Learn more at https://cap.cloud.sap/docs/get-started/.
