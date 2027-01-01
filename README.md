# Monitoring an App Service Web App with Application Insights

## Objective

Deploy a Linux App Service web app with workspace-based Application Insights and a Log Analytics workspace, then validate the monitoring relationship and the running web app.

## Resources Created

- Application Insights `MyWebapp0`, workspace-based, 90 day retention, East US
- Log Analytics workspace `loganalytics`, PerGB2018 pricing tier, 30 day retention
- App Service `mywebapp`, Basic B1, Linux
- App Service plan, Basic B1, 1 instance

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Review Application Insights

Opened `MyWebapp0` and reviewed the failed requests, server response time, server requests, and availability charts, with telemetry stored in the `loganalytics` workspace.

![Application Insights overview](images/02-application-insights-overview.png)

### 2. Review the Log Analytics workspace

Reviewed `loganalytics` and confirmed the pay-as-you-go pricing tier and active status for ingesting telemetry logs and metrics.

![Log Analytics workspace](images/03-log-analytics-workspace.png)

### 3. Verify the App Service web app

Reviewed `mywebapp` and confirmed it was running on Linux with the `mcr.microsoft.com/appsvc/staticsite:latest` container image and its default Azurewebsites domain.

![App Service overview](images/04-app-service-overview.png)

## Validation

The resource visualizer showed `MyWebapp0` connected to the `loganalytics` workspace. Browsing to the web app default domain returned the Nginx welcome page, confirming the app was running and reachable.

![Resource visualizer](images/05-resource-visualizer.png)

![Validate Nginx web app](images/06-validate-nginx-web-app.png)

## Key Learnings

- Workspace-based Application Insights
- Log Analytics workspace retention and pricing tiers
- Application Insights request, response time, and availability charts
- Linux container App Service deployment
- Validating a web app through its default domain
