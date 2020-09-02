# Add redirect URL to xui

If there is ever any issues with logging into PR env with user name / password not recognised, it may be due to the idam redirect uri not being added to XUI in aat. 

It can be added with the below script. Where proxy will need to be set as `export https_proxy=proxyout.reform.hmcts.net:8080`

REMEMBER TO REPLACE THE PR NUMBER

```bash
curl -X PATCH \
  https://idam-api.aat.platform.hmcts.net/testing-support/services/CCD \
  -H 'Content-Type: application/json' \
  -d '[ {
    "operation": "add",
    "field": "redirect_uri",
    "value": "https://xui-unspec-service-pr-REPLACE-ME-WITH-PR-NUMBER.service.core-compute-preview.internal/oauth2redirect"
    } ]'
`​``
