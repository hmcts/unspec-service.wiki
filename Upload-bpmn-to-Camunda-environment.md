```
curl --location --request POST 'http://camunda-api-ENVIRONMENT.service.core-compute-ENVIRONMENT.internal/engine-rest/deployment/create' \
--header 'Accept: application/json' \
--form 'deployment-name=test' \
--form 'enable-duplicate-filtering=false' \
--form 'deploy-changed-only=false' \
--form 'file=@FULL_PATH_TO_FILE'
```

- Where ENVIRONMENT = demo, aat
- Where FULL_PATH_TO_FILE will look something like /Users/samw/Development/unspec-service/src/main/resources/service_acknowledgement.bpmn