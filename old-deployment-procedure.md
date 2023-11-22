# Sunspot

## UI components
* [portal](https://github.com/bizvu/portal/tree/sunspot-dev)

## Services (in alphabetical order):
* [email-sync](https://github.com/bizvu/email-sync/tree/sunspot-dev)
* [email-api](https://github.com/bizvu/email-api/tree/sunspot-dev)
* [event-api](https://github.com/bizvu/event-api/tree/sunspot-dev)
* [kier-forms-api](https://github.com/bizvu/kier-forms-api/tree/sunspot-dev)(in process)
* [kier-kpi-api](https://github.com/bizvu/kier-kpi-api/tree/sunspot-dev)
* [kier-setting-api](https://github.com/bizvu/kier-setting-api/tree/sunspot-dev)
* [kier-ticket-api](https://github.com/bizvu/kier-ticket-api/tree/sunspot-dev)
* [kier-user-api](https://github.com/bizvu/kier-user-api/tree/sunspot-dev)
* [notification-api](https://github.com/bizvu/notification-api/tree/sunspot-dev)
* [smtp-api](https://github.com/bizvu/smtp-api/tree/sunspot-dev)(not being used)
* [template-api](https://github.com/bizvu/template-api/tree/sunspot-dev)(not being used)


## Git Branches
* `sunspot-dev`
  
  Main development branch, merge fix, improvement, feature branches here.

* `sunspot-qa`
  
  QA branch, used to get feedback from the client and get features approved.
  
  Merge `sunspot-dev` here when we want the customer to see the updates.

* `sunspot-prod`
  
  Production, merge `sunspot-qa` here once the customer is happy with the features in QA.

## CI/CD Pipeline
* Prod and QA are deployed manually which is explained below, dev uses rancher pipelines (`.rancher-pipeline.yml`), here are the key steps:

  * `name: Upload config`  - apply repo-specific config maps (if applicable)
  * `name: Deploy`  - deploys the workload to kubernetes
  * `name: Expose`  - exposes the workload via a service

## Deployment

Applicable to `sunspot-qa` and `sunspot-prod`

### Auth0

* Create an API (in the APIs section), the only parameter you're going to need is the base URL of the API that will be accessing this Auth0 app e.g. https://api.sunspot-qa.bizvu.co.uk
* Set up two new apps in sunspot, one for the portal (Single Page Application) and one for services (Machine to Machine), e.g. *sunspot-qa* for portal and *sunspot-qa-m2m* for services.
* Make a note of *Client ID* of both apps and *Client Secret* for machine to machine, we will need these later.
* Select the portal application in Auth0 and add your desired URLs for:
  * Allowed Callback URLs e.g. *https://sunspot.bizvu.co.uk/callback*
  * Allowed Web Origins e.g. *https://sunspot.bizvu.co.uk, https://api.sunspot-qa.bizvu.co.uk*
  * Allowed Logout URLs e.g. *https://sunspot.bizvu.co.uk, https://api.sunspot-qa.bizvu.co.uk*
  * Allowed Origins (CORS) e.g. *https://sunspot.bizvu.co.uk, https://api.sunspot-qa.bizvu.co.uk*

### GCP

* Create a project in GCP if one doesn't already exist
* Create a Datastore
  * Go to *Storage* > *Datastore*
  * Choose *Datastore mode*
  * Select *europe-west-2* for location
  * *Create*
  * Once the datastore has been created, click on *Create Entity* and add an entity of type `emailAccount` with the following properties, replacing `email`, `owner`, `password`, `host` and `port` values with values relevant to your deployment:
    ```
    created = 1532113093566
    email=bizvu@mercuryholidays.com
    id=8f8bedc7-b1cf-46c8-a0dd-436e8072c296
    modified=1532113093566
    owner=6sYPWEId79Jlgcqau8NkBf091AyRvv2G@clients
    password=Bzm13795!
    pop_host=outlook.office365.com
    pop_port=995
    smtp_host=smtp.office365.com
    smtp_port=587
    ```
* Create a bucket
  * Under *Storage* > *Browser*, click the *Create Bucket* button
  * Give it a name, e.g. `sunspot-qa-email-attachment`, replacing `qa` with your environment
  * Next, click on **Continue**, not **Create**
  * Choose *Region* as *Location Type*
  * Select *europe-west-2*
  * The rest of the default settings should be fine, you can now click *Create*
* Create a bucket
  * Under *Storage* > *Browser*, click the *Create Bucket* button
  * Give it a name, e.g. `sunspot-qa-email-event-queue-inbound`, replacing `qa` with your environment
  * Next, click on **Continue**, not **Create**
  * Choose *Region* as *Location Type*
  * Select *europe-west-2*
  * The rest of the default settings should be fine, you can now click *Create*
* Create a bucket
  * Under *Storage* > *Browser*, click the *Create Bucket* button
  * Give it a name, e.g. `sunspot-qa-ticket-attachment`, replacing `qa` with your environment
  * Next, click on **Continue**, not **Create**
  * Choose *Region* as *Location Type*
  * Select *europe-west-2*
  * The rest of the default settings should be fine, you can now click *Create*
* asdf
  * Go to *IAM & Admin* > *IAM*
  * Find an account that ends with `-compute@developer.gserviceaccount.com` and click on the edit button
  * Click on *Add another role*
  * Select *Service Account Token Creator*
  * *Save*
* Create a kubernetes cluster with the following options:
  * location type: `zonal`
  * zone: `europe-west2-a/b/c`
  * click on `Nodes` to set cluster size and machine
  * cluster size / number of nodes: `2`
  * machine type: `n1-highmem-2`
  * click on `default-pools`
  * click on `Security` to set permissions
  * **important!** permissions - these can't be changed after you deploy the cluster so if you get this wrong you will need to recreate the entire cluster
    * permissions settings (at the time of writing) are slightly hidden, when creating a new cluster, there should be *More options* button that reveals a card with more settings, the bit we're interested in is *Security > Access scopes*
    * *Storage* and *Cloud Datastore* are required as a bare minimum and they can be selected after choosing the *Set access for each API* option, however, to avoid having to recreate the cluster in case we need more permissions in the future, selecting *Allow full access to all Cloud APIs* is recommended.
* Deploy RabbitMQ to the cluster
  * Use [this link](https://console.cloud.google.com/marketplace/details/google/rabbitmq?q=rabbitmq%20cluster&project=sunspot-prod&authuser=1&cloudshell=true)
  * Click configure and then deploy, name: event-queue, RabbitMQ username: eventqueue and the default settings should be fine (2 replicas)
* Deploy ElasticSearch to the cluster
  * Use [this link](https://console.cloud.google.com/marketplace/details/google/elasticsearch?project=sunspot-prod&authuser=3&organizationId=876963065355), make sure it's version 6.3.x
  * Click configure and then deploy, the default settings should be fine (default namespace and 2 replicas)
* Set up cloud build triggers
  * In *Tools* > *Cloud Build* > *Triggers* you will need to connect all repositories and create triggers for the branch you want deployed, if you can't see the repos then you don't have the github permissions to do this.
* Deploy workloads
  * If cloud build triggers have been set up correctly, you should now have a list of builds for your repositories, you mean need to do a push to your branch to trigger the build or you can trigger one manually from GCP. Once you have a history of builds, take the images it generated for each repository and replace `image:` parameter in each of the deployment files with the value from GCP.
  * Make sure your `kubectl` is set up and using the correct context for your environment
  * Apply the common config map for your environment, e.g. `kubectl apply -f ./sunspot-common-config-qa.yaml` (more on config maps below)
  * For each of the repositories you're deploying:
    * Apply any repo-specific config maps (usually named `config-<environment>.yaml`), e.g. `kubectl apply -f ./k8s/config-qa.yaml`
    * Apply the workload (usually named `deployment-<environment>.yaml`), e.g. `kubectl apply -f ./k8s/deployment-qa.yaml`
    * Do **NOT** apply the service or ingress files, we will expose the workloads using load balancers in the next step.
* Expose workloads
  * Once your workloads are deployed, open each one of them in google cloud, there should be a prompt for each one of them allowing you to expose it, once you click on that button, you will get a dialog with some default settings. Make sure that the *port* is **80**, the *protocol* **TCP** and most importantly, that the *Service type* is **Load balancer**.
  * If the expose button is not on your workload's page, you can still access the dropdown by clicking *Actions* and *Expose*, make sure that all the settings are set up as described above.
* Deploy and set up an nginx proxy
  * Go to Compute Engine in GCP and create an instance with the following parameters:
    * region: `europe-west2`
    * zone: any of the europe-west2 zones is fine, preferably choose the same one you chose for the cluster
    * machine type: `n1-standard-1`
    * image: `Ubuntu 18.04 LTS Minimal`
    * identity and API access: `Allow default access`
    * firewall:
      * allow both HTTP and HTTPS traffic
    * networking:
      * in *Network interfaces*, edit the default one and change the *External IP* to **Create IP Address**, when prompted give it a name, *Network Service Tier* should be defaulted to **Premium** and that's okay
  * SSH onto the machine
  * NGINX setup
    * `sudo apt-get update`
    * `sudo apt install nginx`
    * `cd /etc/nginx/sites-available`
    * `sudo touch <yourdomain>.bizvu.co.uk` - `<yourdomain>` being something like `sunspot-qa`
    * `sudo touch api.<yourdomain>.bizvu.co.uk` - `<yourdomain>` being something like `sunspot-qa`
    * prepare your files in your editor of choice and paste them into the relevant domain files
      * make sure to use the correct IPs for the load balancers for your deployment, you can easily see IPs for all the load balancers for relevants services on the *Services & Ingress* page in *Kubernetes Engine* section in GCP.
      * the portal one should look something like this:

```

upstream inbox-portal {
  server 10.154.0.2:30006;
  server 10.154.0.5:30006;
}

server {

  root               /var/www/inbox-dev.bizvu.co.uk/html;
  index              index.html index.htm index.nginx-debian.html;

  server_name        inbox-dev.bizvu.co.uk

  location / {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-portal;
  }

  listen             80;
}

```

      * and the API one, something like this:

```

upstream inbox-email-sync-api {
  server 10.154.0.2:30002;
  server 10.154.0.5:30002;
}
upstream inbox-user-api {
  server 10.154.0.2:30009;
  server 10.154.0.5:30009;
}
upstream inbox-notification-api {
  server 10.154.0.2:30005;
  server 10.154.0.5:30005;
}
upstream inbox-event-api {
  server 10.154.0.2:30003;
  server 10.154.0.5:30003;
}
upstream inbox-kpi-api {
  server 10.154.0.2:30004;
  server 10.154.0.5:30004;
}
upstream inbox-settings-api {
  server 10.154.0.2:30007;
  server 10.154.0.5:30007;
}
upstream inbox-ticket-api {
  server 10.154.0.2:30008;
  server 10.154.0.5:30008;
}
upstream inbox-email-api {
  server 10.154.0.2:30001;
  server 10.154.0.5:30001;
}

server {

  root               /var/www/api.inbox-dev.bizvu.co.uk/html;
  index              index.html index.htm index.nginx-debian.html;

  server_name        api.inbox-dev.bizvu.co.uk;

  location /v1/email-sync {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-email-sync-api;
  }

  location /v1/user {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-user-api;
  }

  location /v1/notification {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-notification-api;
  }

  location /v1/event {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-event-api;
  }

  location /v1/kpi {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-kpi-api;
  }

  location /v1/setting {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-settings-api;
  }

  location /v1/ticket {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-ticket-api;
  }

  location /v1/email {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-email-api;
  }

  listen             80;
}

```

Mitel Ignite

```

upstream inbox-ignite {
  server 10.154.0.2:30010;
  server 10.154.0.5:30010;
}

server {

  root               /var/www/ignite.inbox-dev.bizvu.co.uk/html;
  index              index.html index.htm index.nginx-debian.html;

  server_name        ignite.inbox-dev.bizvu.co.uk;

  location / {
    proxy_set_header  X-Forwarded-Host $host:$server_port;
    proxy_set_header  X-Forwarded-Server $host;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass        http://inbox-ignite;
  }

  listen             80;
}

```



    * test your config with `sudo nginx -t`
    * if all is good, symlink these files in `sites-enabled`:
      * `sudo ln -s /etc/nginx/sites-available/api.<yourdomain>.bizvu.co.uk /etc/nginx/sites-enabled/`
      * `sudo ln -s /etc/nginx/sites-available/<yourdomain>.bizvu.co.uk /etc/nginx/sites-enabled/`  
    * apply security check  
      * https://github.com/bizvu/portal/wiki/Upgrading-Nginx
      * https://github.com/bizvu/portal/wiki/Applying-security-page-on-nginx

  * Certbot
    * to allow HTTPS traffic we need a certificate, in order to do that, install certbot with: `sudo apt install certbot`
    * then install a certbot nginx extension: `sudo apt-get install python-certbot-nginx`
    * run certbot: `sudo certbot --nginx`, answer all the prompts, make sure you select the correct time zone and that you disable http traffic, rerouting it to https instead
    * double check your config is okay `sudo nginx -t`
    * restart nginx `sudo service nginx restart`

### Domains
* You will need to add both the portal and api domain to LCN.com, giving both the IP of the machine that hosts the nginx server you've just set up. Use the static IP you created when creating the VM, if you need to remember what it is you can either get it from by going into *Compute Engine* > *VM instances* and selecting your instance or into *Networking* > *VPC network* > *External IP addresses*
* If you don't have access to LCN, ask around, someone else will.

## Creating ES indexes

Not all repositories require ES indexes but because there could be more indexes, in more project in the future, we're not listing them here.

Instead, search for `x-swagger-router-controller: index` in all repos, and if you see a post method for this controller that **isn't** seed, for example something like this:

```
  /index/mail:
    x-swagger-router-controller: index
    post:
      security:
        - Bearer: []
      description: Creates a new mail index
```

Make a `POST` request to this endpoint from postman, curl or your tool of choice, making sure that you provide an `Authorization` header with a Bearer token as value, you can fish one out from your console once the portal is deployed and you have logged in.

## Config Maps

### Common config map

| Name                   | Description                                    | Example value                            |
| ---------------------- | ---------------------------------------------- | ---------------------------------------- |
| SRV_PORT               | The port to serve the app on                   | 80                                       |
| LOG_LEVEL              | [Level of logging](https://github.com/winstonjs/winston#logging-levels) desired | info    |
| BASE_URL               | The port to serve the app on                   | https://sunspot-qa.bizvu.co.uk           |
| PROJECT_ID             | GCP project id                                 | sunspot-qa                               |
| API_URL                | Base URL for services                          | https://sunspot-qa-api.bizvu.co.uk       |
| REQUEST_LIMIT          | Limit permitted for rest api                   | 100kb                                    |
| SESSION_SECRET         | Cookie Session for express                     | mySecret                                 |
| SWAGGER_API_SPEC       | Swagger spec path                              | "/spec"                                  |
| ELASTIC_PROTOCOL       | The protocol to be used for connecting with ES | http                                     |
| ELASTIC_URL            | The URL of the ES instance                     | 10.117.7.233:9200                        |
| AUTH_CLIENT_ID         | Auth0 client ID (portal)                       | IfQCtPZ7Vyd603zIwOXxuagymE80DwGd         |
| AUTH_DOMAIN            | Auth0 domain                                   | sunspot.eu.auth0.com                     |
| AUTH_BASE_URL          | Auth0 base URL                                 | https://sunspot.eu.auth0.com             |
| AUTH_AUDIENCE          | Auth0 audience                                 | https://sunspot-qa-api.bizvu.co.uk/      |
| AUTH_URL               | Auth0 token request url                        | https://sunspot.eu.auth0.com/oauth/token |
| AUTH_M2M_CLIENT_ID     | Auth0 client ID (services)                     | iQqOvW5OgJmI5OHkUYfyP9KeF0mhLQ3Y         |
| AUTH_TYPE              | Auth0 access type                              | client_credentials                       |
| AUTH_M2M_CLIENT_SECRET | Auth0 secret for use in machine to machine     | 4n-4FpZ5_qoyHITO0Bw1NZ9oU9Nhf0hQ-KGe2eouOXZx2MREsd9mlhYih6Q6Yhvj |
| BUCKET_TICKET_ATTACHMENT_NAME | Attachments files added to tickets     | sunspot-dev-ticket-attachment |

Example yaml:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: common-config-qa
  namespace: default
data:
  SRV_PORT: "80"
  LOG_LEVEL: info
  BASE_URL: https://sunspot-qa.bizvu.co.uk
  PROJECT_ID: sunspot-qa
  API_URL: https://sunspot-qa-api.bizvu.co.uk
  REQUEST_LIMIT: 100kb
  SESSION_SECRET: mySecret
  SWAGGER_API_SPEC: "/spec"
  # ELASTIC
  ELASTIC_PROTOCOL: http
  ELASTIC_URL: 10.117.7.233:9200
  # AUTH0
  AUTH_CLIENT_ID: IfQCtPZ7Vyd603zIwOXxuagymE80DwGd
  AUTH_DOMAIN: sunspot.eu.auth0.com
  AUTH_BASE_URL: https://sunspot.eu.auth0.com
  AUTH_AUDIENCE: https://sunspot-qa-api.bizvu.co.uk/
  AUTH_URL: https://sunspot.eu.auth0.com/oauth/token
  # AUTH0 M2M
  AUTH_M2M_CLIENT_ID: iQqOvW5OgJmI5OHkUYfyP9KeF0mhLQ3Y
  AUTH_TYPE: client_credentials
  AUTH_M2M_CLIENT_SECRET: 4n-4FpZ5_qoyHITO0Bw1NZ9oU9Nhf0hQ-KGe2eouOXZx2MREsd9mlhYih6Q6Yhvj
```

### `template-api` config map

| Name                   | Description                                    | Example value                            |
| ---------------------- | ---------------------------------------------- | ---------------------------------------- |
| APP_ID                 | ID of the app                                  | template-api                             |
| SUPPLIER_TEMPLATE      | ID of the supplier template                    | bb83ea60-7f61-11e8-adde-730061e06d35     |

Example yaml:

```
apiVersion: v1
kind: ConfigMap
metadata:
  labels:
    app: template-api
  name: template-api-config-qa
  namespace: default
data:
  APP_ID: template-api
  SUPPLIER_TEMPLATE: bb83ea60-7f61-11e8-adde-730061e06d35
```

### `smtp-api` config map

| Name                   | Description                                    | Example value                            |
| ---------------------- | ---------------------------------------------- | ---------------------------------------- |
| APP_ID                 | ID of the app                                  | smtp-api                                 |
| ETHEREAL_USER          |                                                | armani5@ethereal.email                   |
| ETHEREAL_PASSWORD      |                                                | xn5DWMxTJRzssyNZek                       |
| SENDER_EMAIL           |                                                | test.orders@tradedirect.uk.com           |
| SENDGRID_USER          |                                                | apikey                                   |
| SENDGRID_PASSWORD      |                   | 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 |
| SHADOW_PRODUCTION      |                                                | "false"                                  |

Example yaml:

```
apiVersion: v1
kind: ConfigMap
metadata:
  labels:
    app: smtp-api
  name: smtp-api-config-qa
  namespace: default
data:
  APP_ID: smtp-api
  ETHEREAL_USER: armani5@ethereal.email
  ETHEREAL_PASSWORD: xn5DWMxTJRzssyNZek
  SENDER_EMAIL: test.orders@tradedirect.uk.com
  SENDGRID_USER: apikey
  SENDGRID_PASSWORD: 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
  SHADOW_PRODUCTION: "false"
```

### `notification-api` config map

| Name                   | Description                                    | Example value                            |
| ---------------------- | ---------------------------------------------- | ---------------------------------------- |
| APP_ID                 | ID of the app                                  | notification-api                         |
| EMAIL                  |                                                | bvdemo@bizvu.co.uk                       |
| PASSWORD               |                                                | bizvu@emailalert123                      |
| SMTP                   |                                                | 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 |
| BUCKET_ATTACHMENT_NAME |                                                | sunspot-email-attachment                 |
| SENDGRID_USER          |                                                | apikey                                   |
| SENDGRID_PASSWORD      |                                                | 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 |

Example yaml:

```
apiVersion: v1
kind: ConfigMap
metadata:
  labels:
    app: notification-api
  name: notification-api-config-qa
  namespace: default
data:
  EMAIL: bvdemo@bizvu.co.uk
  PASSWORD: bizvu@emailalert123
  SMTP: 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
  BUCKET_ATTACHMENT_NAME: sunspot-email-attachment
  APP_ID: notification-api
  SENDGRID_USER: apikey
  SENDGRID_PASSWORD: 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
```

### `kier-user-api` config map

| Name                   | Description                                    | Example value                            |
| ---------------------- | ---------------------------------------------- | ---------------------------------------- |
| AUTH_API               | Auth0 API endpoint                             | https://sunspot.eu.auth0.com/api/v2      |
| AUTH_USER_AUDIENCE     |                                                | https://sunspot.eu.auth0.com/api/v2/     |

Example yaml:

```
apiVersion: v1
kind: ConfigMap
metadata:
  labels:
    app: user-api
  name: user-api-config-dev
  namespace: default
data:
  AUTH_API: https://sunspot.eu.auth0.com/api/v2
  AUTH_USER_AUDIENCE: https://sunspot.eu.auth0.com/api/v2/
```

## Updating the workloads

To do a rolling update, select the image that was built for your branch from *Cloud Build* History, select your workload in *Kubernetes Engine*, select *Actions* > *Rolling Update*, populate it with the ID of the build and apply.

If your environment variables have changed, remember to reapply your deployment file.