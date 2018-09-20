# Setup Guide

## Set up a Google Cloud project
As per [the README](https://github.com/google/ts-bridge), it is recommended to make the project that hosts ts-bridge separate from the rest of your infrastructure.

1. Log in to [GCP](https://console.cloud.google.com) and [create a new Google Cloud project](https://console.cloud.google.com/projectcreate)
1. Ensure the new project is [linked to a billing account](https://console.cloud.google.com/billing/linkedaccount) (Note that the Stackdriver free tier can accommodate up to about 220 metrics.  If you have already consumed your free quota with other usage, the incremental cost per metric is between US$2.32 and US$0.55 per month, depending on which pricing tier you are already in.)
1. Enable [stackdriver monitoring](https://console.cloud.google.com/monitoring) for the new project. When prompted:
   * Create a new stackdriver account for the project
   * Monitor only the new project (it should be selected by default)
   * Skip AWS setup and agent installation
   * Choose whether to receive email status reports for the project

## Set up your dev environment
We recommend using [Cloud Shell](https://cloud.google.com/shell/) to run these commands.  Shared dev environments can be set up using a git repository and [open-in-cloud-shell links](https://cloud.google.com/shell/docs/open-in-cloud-shell).

1. If you are **not** using Cloud Shell:
   * Install [go](https://golang.org/)
   * Download and install the [Cloud SDK for Go](https://cloud.google.com/sdk/docs/)
     * Initialize with the following commands to set the linked project and auth cookie:
       * `gcloud init`
       * `gcloud auth application-default login`
   * Download and install the [original App Engine SDK for Go](https://cloud.google.com/appengine/docs/standard/go/download) (Expand the "Previous App Engine SDK" header to see it)
1. Clone the ts-bridge source
   * `go get github.com/google/ts-bridge/...`
   * The ts-bridge source code should appear in ~/gopath/src/github.com/google/ts-bridge/

## End to end test (dev server)
1. Ensure that you either have Owner permissions for the whole Cloud project, or at minimum the "Monitoring Editor" role
1. If using a service account to authenticate, set the [Application Default Credentials](https://cloud.google.com/docs/authentication/production) environment variable to your auth key file
   * `export GOOGLE_APPLICATION_CREDENTIALS=/path/to/file.json`
1. Create a ts-bridge config with 0 metrics
   * `cd ~/gopath/src/github.com/google/ts-bridge/app; cp metrics.yaml.example metrics.yaml`
   * Edit the yaml file, remove the datadog_metrics sample content, and copy in the name of the project you just created into the stackdriver_destinations section.
   * Your metrics.yaml file should look like this:
   ```
   datadog_metrics:
   stackdriver_destinations:
     - name: stackdriver
       project_id: "your-project-name"
   ```
1. Turn on the status page (uncomment #ENABLE_STATUS_PAGE: "yes" in app.yaml)
1. Launch a dev server
   * `dev_appserver.py app.yaml --port 18080`
1. Test via localhost/sync
   * `curl http://localhost:18080/sync`
1. Verify that no error messages are shown.  Troubleshooting guide:

   | Error message | Remedy |
   | --- | --- |
   | ERROR: StatsCollector: rpc error: code = PermissionDenied desc = The caller does not have permission | Ensure the authenticating user has at least the “Monitoring Editor” role |

1. Configure metrics by getting auth links from datadog and copying over sli queries into metrics.yaml
   * Get your [API and application keys](https://docs.datadoghq.com/api/?lang=go#overview) from DataDog
   * Your metrics.yaml.file should now look something like this:
   ```
   datadog_metrics:
     - name: your_first_sli_name
       query: "your sli query (copied from your datadog dashboard)"
       api_key: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
       application_key: bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
       destination: stackdriver
     - name: your_second_sli_name
       query: "your sli query (copied from your datadog dashboard)"
       api_key: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
       application_key: bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
       destination: stackdriver
   stackdriver_destinations:
     - name: stackdriver
       project_id: "your-project-name"
   ```
   * see https://github.com/google/ts-bridge for more configuration documentation
1. Test metric ingestion via localhost/sync
   * `curl http://localhost:18080/sync`
1. Verify that metrics are visible on status page
   * In Cloud Shell, click the ‘web preview’ button and change the port to 18080
   * If running on a local workstation, browse to http://localhost:18080/
1. Verify that metrics are visible in the [Stackdriver UI](https://app.google.stackdriver.com/metrics-explorer)
1. Kill the local dev server

## Deploy in production
1. Ensure that you either have Owner permissions for the whole Cloud project, or at minimum the "App Engine Admin" and "Cloud Scheduler Admin" roles
1. Disable the status page (comment out ENABLE_STATUS_PAGE: "yes" in app.yaml)
   * You are free to leave the status page enabled, but be aware that it will be publicly accessible once you deploy unless you take steps to secure it with the [Identity-Aware Proxy (IAP)](https://console.cloud.google.com/security/iap)
1. Create the App Engine application
   * `gcloud app create`
   * Choose the App Engine region.  If you are using ts-bridge to import metrics originating from a system running on GCP, you should run ts-bridge in a different Cloud region from the system itself to ensure independent failure domains.
1. Deploy app
   * `goapp deploy -application <your_project_name> -version live`
1. Verify in the Stackdriver metrics explorer that metrics are being imported once a minute

## Maintenance automation
SLI definitions and SLO targets change over time. It is possible to keep Datadog and Stackdriver manually aligned, but experience shows that without automation, there will be mistakes.

1. Autogenerate ts-bridge config from datadog SLI queries or generate both datadog config and ts-bridge config from the same source
1. Automate ts-bridge app deployment