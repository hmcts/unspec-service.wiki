# Add redirect URL to xui

If there is ever any issues with logging into PR env with user name / password not recognised, it may be due to the idam redirect uri not being added to XUI in aat. 

It can be added with the below script. Where proxy will need to be set as `export https_proxy=proxyout.reform.hmcts.net:8080`

REMEMBER TO REPLACE THE PR NUMBER

```bash
curl -X PATCH \
  https://idam-api.aat.platform.hmcts.net/testing-support/services/XUI \
  -H 'Content-Type: application/json' \
  -d '[ {
    "operation": "add",
    "field": "redirect_uri",
    "value": "https://xui-unspec-service-pr-REPLACE-ME-WITH-PR-NUMBER.service.core-compute-preview.internal/oauth2redirect"
    } ]'
```



# Get field names from json 

Returns a list of field names to console

```bash
#!/usr/bin/env bash

set -eu

dir=$(dirname ${0})

jq -r '.[] | .ID' ${dir}/CaseField.json | while read args; do
  echo $args
done

```



# Connect to preview database
1. Forward postgres pod to localhost:
```bash
k port-forward unspec-service-pr-${PR_NUMBER}-postgresql-0 -n unspec 9999:5432
```
2. Establish DB connection:
* host: localhost
* port: 9999
* database: postgres
* user/password: hmcts



# Reset Wiremock mappings
```curl -X POST http://localhost:8765/__admin/mappings/reset```



# Remove stuck PR
Run this script to remove all PR's resources and re-run the build on Jenkins afterwards.

```bash
#!/bin/bash

PR_NUM=pr-${1}
echo "Pull Request: " ${PR_NUM}
helm list -n unspec | grep ${PR_NUM} | awk '{print $1}' | xargs helm uninstall -n unspec
kubectl get deploy -n unspec | grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete deploy -n unspec
kubectl get job -n unspec | grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete job -n unspec
kubectl get statefulset -n unspec| grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete statefulset -n unspec
kubectl get svc -n unspec| grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete svc -n unspec
kubectl get po -n unspec| grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete po -n unspec
kubectl get secret -n unspec| grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete secret -n unspec
kubectl get PodDisruptionBudget -n unspec| grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete PodDisruptionBudget -n unspec
kubectl get ing -n unspec| grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete ing -n unspec
kubectl get configmaps -n unspec | grep ${PR_NUM} | awk '{print $1}' | xargs kubectl delete configmaps -n unspec
```

# Force ES reindex in data store db

Run this sql query on data store to force es reindex of any current cases in data store.

```
update case_data
set last_modified = NOW() + interval '2 minutes'
where jurisdiction = 'CIVIL'
and case_type_id = 'UNSPECIFIED_CLAIMS';
```