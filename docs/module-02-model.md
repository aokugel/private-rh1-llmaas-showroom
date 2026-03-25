# Introduction to your environment

Our first step is to get accustomed to our environment and its components.

Our home base will be our OpenShift cluster web console:

> **Note:** If you are accessing these instructions through our Red Hat Demo Platform workshop, the information below will render properly with unique values. If you are accessing the instructions separately for your own cluster, from the GitHub repository, you will instead see placeholder values.

**Console URL**: [https://console-openshift-console.<CLUSTER_DOMAIN>/](https://console-openshift-console.<CLUSTER_DOMAIN>/)

**Login Credentials**:

1. **User**: <USER_NAME>
2. **Password**: <PASSWORD>

From here, we will navigate to and between the following environments throughout our workshop:

* **Cluster Argo CD**
  * We may use this app to view our GitOps application deployments. This may be useful if you need to check the health of any of our apps.
* **Grafana**
  * A dashboard interface that will show us model usage metrics.
* **Red Hat OpenShift AI**
  * Where we will view and manage our model deployments and other MLOps/LLMOps tasks and agentic resources.
* **Red Hat OpenShift Dev Spaces**
  * Where we will go into our developer persona and leverage our model as a service setup for coding tasks.

You may find and go to these applications via our navigation button in the web console:

![Apps menu](images/apps-menu.png)

Now that you know how to get around, your adventure begins!

## View model deployment

OpenShift AI provides a web-based dashboard interface to deploy and manage models with ease, at scale and in conjunction with other critical AI assets like MCP servers or evaluation tooling.

Let's get connected.

**Open the OpenShift AI Dashboard**

Click the navigation button and select **Red Hat OpenShift AI** from the drop-down menu.

![Navigate to RHOAI](images/nav-rhoai.png)

If prompted, login again with your user credentials to the OpenShift AI dashboard.

Once authenticated you will see the following home page:

![RHOAI Dashboard](images/rhoai-dashboard.png)

Now, go to the `Gen AI Studio` section of the dashboard and select `AI asset endpoints`.

![Navigate to Gen AI Studio](images/nav-genaistudio.png)

In the AI asset endpoints page, change the project from `grafana` to `Workspace userx` with `x` equal to your assigned user number.

![Change project](images/genaistudio-changeproject.png)

Now you may view your available asset endpoints.

You will not see any available models under the `Models` tab. Why? Because you do not have a model deployed in this project (project = namespace).

We do, however, have a model deployed in a separate namespace managed by our cluster admin. This admin has set up a `Models as a Service` architecture for our organization with a central model they have deployed and now manage that is available for use by remote teams across the organization.

We will not be able to manage the model deployment with our simple user privileges, but we can access its endpoint information via the `Models as a service` tab.

![MaaS tab](images/maas-tab.png)

Select the tab. You will see your admin has deployed one model for you to use: `qwen-4b-instruct`

![MaaS model](images/maas-model.png)

We need the endpoint for the next section. Select `View` under the `External endpoint` column:

![View endpoint](images/view-endpoint.png)

Copy the MaaS route into a separate note file on your computer for safekeeping.

![Copy route](images/copy-route.png)

Now, click `Generate API token`.

![Generate token](images/generate-token.png)

Copy this value along with your route endpoint.

![Copy token](images/copy-token.png)

Now that we have our model connection details, we can proceed to our development environment to leverage the model.
