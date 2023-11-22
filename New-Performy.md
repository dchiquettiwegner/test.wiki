# New Customer 

1. Create a new GCP Project

2. Create a service account on the project
```
gcloud iam service-accounts create performy-sa \
    --project=$PROJECT
```
3. Grant Required Permissions to Service Account
```
gcloud projects add-iam-policy-binding $PROJECT \
    --member "serviceAccount:performy-sa@$PROJECT.iam.gserviceaccount.com" \
    --role "roles/datastore.user"

gcloud projects add-iam-policy-binding $PROJECT \
    --member "serviceAccount:performy-sa@$PROJECT.iam.gserviceaccount.com" \
    --role "roles/storage.objectAdmin"

gcloud projects add-iam-policy-binding $PROJECT \
    --member "serviceAccount:performy-sa@$PROJECT.iam.gserviceaccount.com" \
    --role "roles/iam.serviceAccountTokenCreator"
```
Performy currently requires three permissions: Storage, Datastore and ability to create Tokens (for image download - needs fixing!)



# New Performy

1. Create Ip Address
```
gcloud compute addresses create $IP_ADDRESS_NAME --project=bizvu-production-cloud --global
```
2. Add LCN entries for

```
performy.$CUTOMERCODE.bizvu.co.uk
api.performy.$CUTOMERCODE.bizvu.co.uk
```

3. Grant Access for Bizvu Production Cloud to Projects Service Account
```
gcloud iam service-accounts add-iam-policy-binding performy-sa@$PROJECT.iam.gserviceaccount.com \
    --role roles/iam.workloadIdentityUser \
    --member "serviceAccount:bizvu-production-cloud.svc.id.goog[$K8_NAMESPACE/performy-sa]" \
    --project=$PROJECT
```

4. Make costs incurred charged to customer Project 

```
gcloud projects add-iam-policy-binding \
--role=roles/serviceusage.serviceUsageConsumer \
--member=serviceAccount:bizvu-production-cloud.svc.id.goog[$K8_NAMESPACE/performy-sa] \
$PROJECT
```

OR

```
 gcloud projects add-iam-policy-binding $PROJECT \
    --member "serviceAccount:bizvu-production-cloud.svc.id.goog[$K8_NAMESPACE/performy-sa]" \
    --role "roles/serviceusage.serviceUsageConsumer"
```