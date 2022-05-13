### Virtualized deployment

This documentation and webcasts were put together using a public epiDonate deployment in the popular [Replit](https://replit.com) Cloud hosting service. This has the advantage that the deployments can be made public, and the file contents can be inspected by anyone at https://replit.com/@jonasalmeida/donate without compromising the configuration of this deployment. Case in point, a public user can see the files but cannot edit them directly, only through and to the extent that the API was developed to enable. A number of other virtualized hosting environments such as [Heroku](https://www.heroku.com) and [digital ocean](https://www.digitalocean.com) will work just as well.

### epiDonate in Google Cloud

If you already know all of this, and want to go straight to the Google FaaS deployment with Google CLoud Platform functions and storage, see the "faas" brach at https://github.com/episphere/donate/tree/faas .

### epiDonate demonstration public deployment in Replit

Start [here](https://replit.com/@jonasalmeida/donate) and click on "show files"

![](https://episphere.github.io/donate/replPublic.png)

and then start the service by clicking on the play symbol. Clicking on "open website" will show the service.

![](https://episphere.github.io/donate/replStarted.png)

### Serverless deployment

The full advantage and scalability of epiDonate is, however, not as a deployment in a Cloud hosted virtual machine, as in Replit, but as aFunction-as-a-Service (FaaS), for short "[serverless](https://en.wikipedia.org/wiki/Serverless_computing)". In such a deployment, the management of the epiDonate service, from storage to security and auditing, are provided as part of the managed cloud deployment. Popular cloud FaaS include [Google functions](https://cloud.google.com/functions), [AWS Lambda](https://aws.amazon.com/lambda/), and [Azure functions](https://docs.microsoft.com/en-us/azure/azure-functions). The FaaS version of epiDonate configured for Google deployment is provided in the [faas branch of the epidonate repository](https://github.com/episphere/donate/tree/faas).
