Before you begin you will need to know the `code` for the new instance which will be used to identify the instance. 

i.e `trailfinder`

Which is then used to create:
* a GCP project with Id `trailfinders`
* an auth0 Tenant with id `trailfinders`
* DNS A records: 
* `https://trailfinders.bizvu.co.uk` 
* `https://api.trailfinders.bizvu.co.uk` 
* Helm & Helmsman configuration in the infrastructure project

# Auth0

1. Create a new tenant within EU

2. Create an API with identifier `https://api.${instance_code}.bizvu.co.uk` 

3. Create a Single Page App With name `Inbox`

* Set `Allowed Callback URLs` to `https://${instance_code}.bizvu.co.uk/callback`
* Set `Allowed Logout URLs` to `https://${instance_code}.bizvu.co.uk`
* Set `Allowed Web Origins` to `https://${instance_code}.bizvu.co.uk`
* Set `Allowed Origins (CORS)` to `https://${instance_code}.bizvu.co.uk`
* In `Connections` turn off `Social`

5. Create a `Machine to Machine` App called `Inbox API` with access to the API (created above) and the management api with ALL scopes granted

6. Remove all default Applications automatically created by Auth0. You should only be left with two Applications.

7. Under `Connections` -> `Database` ->  `Username-Password-Authentication` turn on `Disable Sign Ups`

8. Under `Actions` create a custom action called Enrich Token with code:

```
exports.onExecutePostLogin = async (event, api) => {
  const user = event.user;
  user.app_metadata = user.app_metadata || {};
  user.user_metadata = user.user_metadata || {};

  const namespace = 'https://bizvu.co.uk/';

  api.idToken.setCustomClaim(`${namespace}role`, user.app_metadata.role)
  api.idToken.setCustomClaim(`${namespace}businessUnits`, user.app_metadata.businessunit || [])
  api.idToken.setCustomClaim(`${namespace}email`, event.user.email)

  api.accessToken.setCustomClaim(`${namespace}role`, user.app_metadata.role)
  api.accessToken.setCustomClaim(`${namespace}businessUnits`, user.app_metadata.businessunit || [])
  api.accessToken.setCustomClaim(`${namespace}email`, event.user.email)
};

```

And Drag it between start and complete flow as show in image below:

<img width="1261" alt="Screenshot 2022-04-13 at 16 55 54" src="https://user-images.githubusercontent.com/13101639/163221325-20806f2e-76d3-4ec9-a5f8-3027238a3e79.png">


8. Under `Rules` create a new Rule called `Enrich Token` with code:

```
function (user, context, callback) {
  var namespace = 'https://experimenz.com/';
  user.app_metadata = user.app_metadata || {};
  user.user_metadata = user.user_metadata || {};
  context.idToken[namespace+"name"] = user.name;
  context.idToken[namespace+"pic"] = user.picture;
  context.idToken[namespace+"email"] = user.email;
  context.idToken[namespace+"role"] = user.app_metadata.role;
  context.idToken[namespace+"orgId"] = user.app_metadata.orgId;
  context.idToken[namespace+"businessUnits"] = user.app_metadata.businessunit || [];
  callback(null, user, context);
}
```

9. Under `Universal Login` Set the `Company Logo`, `Primary Color` & `Page Background Color`.
you may wish to come back to this step.

10. Create your user and after it is created on app_metadata field insert:

```

{
  "businessunit": [],
  "role": "administrator"
}

```


# GCP 

Follow [GCP Project config](https://github.com/bizvu/inbox-infrustructure/wiki/New-Inbox-Procedure)

***

2. Datastore

* Go to `datastore` you will be asked to configure it. 
* Choose `Datastore mode`
* Select europe-west-2 for location
* Create - this will take a few mins

***

3. Buckets

* Navigate to storage 
* Create four new buckets in `Region` `eu-west-2` called:
  * `${instance_code}`
  * `${instance_code}-backups` (choose checkbox to Enforce public access prevention on this bucket)
* On Choose how to control access to object choose `fine grained`
* The other default options are fine
* Give permission to access bucket by going to IAM & admin > IAM, Find the App Engine default service account and add the Service Account Token Creator role
***


# Deploy Services

**DO NOT DEPLOY MIGRATION SERVICE YET**

1. Checkout the [infrastructure project](https://github.com/bizvu/infrastructure)

2. Under Directory `helm` ->  `values` -> `prod` -> `inbox` create a new directory called ${instance_code}

3. Copy / Recreate files for all deployables (Not covered in this guide - I assume you know what your deploying and how to configure it)

4. Navigate to root dir and create a file called `helmsman-inbox-${instance_code}-prod.yaml` 

5. Define in above file deployables

6.  Set your kubernetes context to the new cluster

```
kubectl config get-contexts
kubectl config use-context ${cluster-id}
```

If you havent connected to the cluster yet you can grab the connections details from the cluster in the GCP console. 

7. Test deploy by running helmsman without applying

```
helmsman -f ./helmsman-inbox-${instance_code}-prod.yaml 

```

Check the output and confirm its correct.

8. Deploy Services 

**DO NOT DEPLOY MIGRATION SERVICE YET**

```
helmsman --apply -f ./helmsman-inbox-${instance_code}-prod.yaml 

```

10. Check the workloads have deployed correctly and are running



# Create backup routine 

Follow this googlag [Guide](https://cloud.google.com/datastore/docs/schedule-export) using the backup bucket you created earlier

Make sure you run it and check the backup ends up in the backup bucket



# Create Elastic Search Mapping for Tickets and emails

Go to page https://${instance_code}/admin/elasticsearch and click on the button +(Create index) under ticket and email to create index with proper mapping

<img width="1124" alt="Screenshot 2023-01-19 at 14 13 56" src="https://user-images.githubusercontent.com/13101639/213464928-2d02261d-2c41-405b-a1b7-f0b543206232.png">
