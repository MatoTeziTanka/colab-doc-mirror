[//]: # (Source: https://cloud.google.com/colab/docs/release-notes)
[//]: # (Synced: 2026-02-04T19:53:18Z)

Skip to main content 

[ ![Google Cloud Documentation](https://www.gstatic.com/devrel-devsite/prod/v0079f7325df1e0b784a1ccbfee37e53c0b91b20a7fc0e564436ed01ec55d2539/clouddocs/images/lockup.svg) ](/)

  * 


[ Technology areas ](https://docs.cloud.google.com/docs)

  * [ AI and ML  ](https://docs.cloud.google.com/docs/ai-ml)
  * [ Application development  ](https://docs.cloud.google.com/docs/application-development)
  * [ Application hosting  ](https://docs.cloud.google.com/docs/application-hosting)
  * [ Compute  ](https://docs.cloud.google.com/docs/compute-area)
  * [ Data analytics and pipelines  ](https://docs.cloud.google.com/docs/data)
  * [ Databases  ](https://docs.cloud.google.com/docs/databases)
  * [ Distributed, hybrid, and multicloud  ](https://docs.cloud.google.com/docs/dhm-cloud)
  * [ Generative AI  ](https://docs.cloud.google.com/docs/generative-ai)
  * [ Industry solutions  ](https://docs.cloud.google.com/docs/industry)
  * [ Migration  ](https://docs.cloud.google.com/docs/migration)
  * [ Networking  ](https://docs.cloud.google.com/docs/networking)
  * [ Observability and monitoring  ](https://docs.cloud.google.com/docs/observability)
  * [ Security  ](https://docs.cloud.google.com/docs/security)
  * [ Storage  ](https://docs.cloud.google.com/docs/storage)



[ Cross-product tools ](https://docs.cloud.google.com/docs/cross-product-overviews)

  * [ Access and resources management  ](https://docs.cloud.google.com/docs/access-resources)
  * [ Costs and usage management  ](https://docs.cloud.google.com/docs/costs-usage)
  * [ Infrastructure as code  ](https://docs.cloud.google.com/docs/iac)
  * [ SDK, languages, frameworks, and tools  ](https://docs.cloud.google.com/docs/devtools)



`/`

[ Console ](//console.cloud.google.com/)

  * English
  * Deutsch
  * Español – América Latina
  * Français
  * Português – Brasil
  * 中文 – 简体
  * 日本語
  * 한국어

Sign in

[ ![](https://docs.cloud.google.com/_static/clouddocs/images/icons/categories/ai-and-machine-learning-color.svg) ](https://docs.cloud.google.com/colab/docs)

  * [ Colab Enterprise ](https://docs.cloud.google.com/colab/docs)



[Start free](//console.cloud.google.com/freetrial)

[ Overview ](https://docs.cloud.google.com/colab/docs) [ Guides ](https://docs.cloud.google.com/colab/docs/introduction) [ Reference ](https://docs.cloud.google.com/colab/docs/reference) [ Resources ](https://docs.cloud.google.com/colab/docs/release-notes)

[ ![Google Cloud Documentation](https://www.gstatic.com/devrel-devsite/prod/v0079f7325df1e0b784a1ccbfee37e53c0b91b20a7fc0e564436ed01ec55d2539/clouddocs/images/lockup.svg) ](/)

  * 


  * [ Technology areas  ](/docs)
    * More 
    * [ Overview  ](/colab/docs)
    * [ Guides  ](/colab/docs/introduction)
    * [ Reference  ](/colab/docs/reference)
    * [ Resources  ](/colab/docs/release-notes)
  * [ Cross-product tools  ](/docs/cross-product-overviews)
    * More 
  * [ Console  ](//console.cloud.google.com/)



  * Colab Enterprise

  * [Pricing](https://cloud.google.com/colab/pricing)
  * [Quotas and limits](/colab/docs/quotas)
  * [Release notes](/colab/docs/release-notes)
  * [Locations](/colab/docs/locations)
  * [Billing questions](/colab/docs/billing-questions)


  * [ AI and ML  ](/docs/ai-ml)
  * [ Application development  ](/docs/application-development)
  * [ Application hosting  ](/docs/application-hosting)
  * [ Compute  ](/docs/compute-area)
  * [ Data analytics and pipelines  ](/docs/data)
  * [ Databases  ](/docs/databases)
  * [ Distributed, hybrid, and multicloud  ](/docs/dhm-cloud)
  * [ Generative AI  ](/docs/generative-ai)
  * [ Industry solutions  ](/docs/industry)
  * [ Migration  ](/docs/migration)
  * [ Networking  ](/docs/networking)
  * [ Observability and monitoring  ](/docs/observability)
  * [ Security  ](/docs/security)
  * [ Storage  ](/docs/storage)


  * [ Access and resources management  ](/docs/access-resources)
  * [ Costs and usage management  ](/docs/costs-usage)
  * [ Infrastructure as code  ](/docs/iac)
  * [ SDK, languages, frameworks, and tools  ](/docs/devtools)



  * [ Home ](https://docs.cloud.google.com/)
  * [ Documentation ](https://docs.cloud.google.com/docs)
  * [ AI and ML ](https://docs.cloud.google.com/docs/ai-ml)
  * [ Colab Enterprise ](https://docs.cloud.google.com/colab/docs)
  * [ Resources ](https://docs.cloud.google.com/colab/docs/release-notes)



Send feedback 

#  Colab Enterprise release notes Stay organized with collections  Save and categorize content based on your preferences. 

This page documents production updates to Colab Enterprise. Check this page for announcements about new or updated features, bug fixes, known issues, and deprecated functionality. Colab Enterprise is a component of Vertex AI. For information on all Vertex AI releases, see the [Vertex AI release notes](/vertex-ai/docs/release-notes). 

You can see the latest product updates for all of Google Cloud on the [ Google Cloud](/release-notes) page, browse and filter all release notes in the [Google Cloud console](https://console.cloud.google.com/release-notes), or programmatically access release notes in [BigQuery](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=google_cloud_release_notes&t=release_notes&page=table). 

To get the latest product updates delivered to you, add the URL of this page to your [feed reader](https://wikipedia.org/wiki/Comparison_of_feed_aggregators), or add the [feed URL](https://docs.cloud.google.com/feeds/colabenterprise-release-notes.xml) directly. 

## January 21, 2026

Feature

**BigFrames, BigQuery ML, and Google Cloud Serverless for Apache Spark**

The Data Science Agent supports BigFrames, BigQuery ML, and Google Cloud Serverless for Apache Spark. Previously, these capabilities were supported only when using Colab Enterprise notebooks in BigQuery.

## December 17, 2025

Feature

**Post-startup scripts**

[Generally available (GA)](https://cloud.google.com/products#product-launch-stages): You can use a post-startup script to perform tasks after the startup process of your Colab Enterprise runtime. For example, you can use a post-startup script to install specific packages or make specific changes to your runtime's VM. For more information, see [Use a post-startup script](/colab/docs/post-startup-script).

## November 10, 2025

Feature

The default latest Python version is now 3.12. See [Python versions](/colab/docs/runtimes#python).

## October 20, 2025

Feature

**Visualization cells**

[Preview](https://cloud.google.com/products#product-launch-stages): You can use visualization cells to generate interactive and editable visualizations from within a Colab Enterprise notebook. You can configure the chart type, aggregation, colors, labels, and other aspects of the visualization to help you explore data and discover insights. For more information, see [Use visualization cells](/colab/docs/visualization-cells).

## October 14, 2025

Feature

**SQL cells**

[Preview](https://cloud.google.com/products#product-launch-stages): You can use SQL cells to write, edit, and run SQL queries directly from your Colab Enterprise notebooks. For more information, see [Use SQL cells](/colab/docs/sql-cells).

## October 07, 2025

Feature

**Post-startup scripts**

[Preview](https://cloud.google.com/products#product-launch-stages): You can use a post-startup script to perform tasks after the startup process of your Colab Enterprise runtime. For example, you can use a post-startup script to install specific packages or make specific changes to your runtime's VM. For more information, see [Use a post-startup script](/colab/docs/post-startup-script).

## August 05, 2025

Feature

[Generally available](https://cloud.google.com/products#product-launch-stages): You can consume reservations with Colab Enterprise runtimes. Reservations of Compute Engine zonal resources help you gain a high level of assurance that your runtimes have the necessary resources to run. For more information, see [Use reservations with Colab Enterprise](/colab/docs/reservations).

## August 04, 2025

Feature

You can now use the new Data Science Agent to automate exploratory data analysis, perform machine learning tasks, and deliver insights from within a Colab Enterprise notebook. To get started, see [Use the Data Science Agent](/colab/docs/use-data-science-agent). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

## June 30, 2025

Feature

[Preview](https://cloud.google.com/products#product-launch-stages): You can consume reservations with Colab Enterprise runtimes. Reservations of Compute Engine zonal resources help you gain a high level of assurance that your runtimes have the necessary resources to run. For more information, see [Use reservations with Colab Enterprise](/colab/docs/reservations).

## May 28, 2025

Feature

Python 3.11 is now available in Colab Enterprise. Existing runtimes and runtime templates will remain using Python 3.10. For more information, see [Python versions](/colab/docs/runtimes#python).

Feature

When you create a runtime template, you can now configure it to use the latest Python version available to Colab Enterprise, or you can specify the Python version. Using `Latest` is a new option that means when a new version of Python is introduced to Colab Enterprise, runtimes that you create will use the latest Python version.

Existing runtime templates and runtimes remain using their current Python version (Python 3.10). This includes existing auto-generated default runtime templates. To create default runtime templates that use `Latest`, you must do one of the following:

  * Delete the existing default runtime templates. Then, when a new default runtime template is created, the Python version will be set to Latest.
  * [Change a runtime template's Python version](/colab/docs/runtimes#change-python-version) by using the REST API.



## April 29, 2025

Feature

Gemini in Colab Enterprise, which is a product in the Gemini for Google Cloud portfolio, now includes additional capabilities in [Preview](https://cloud.google.com/products/#product-launch-stages). See the following:

  * [Chat about your notebook with Gemini](/colab/docs/chat)
  * [Explain code cells with Gemini assistance](/colab/docs/explain-cells)
  * [Explain and fix errors with Gemini assistance](/colab/docs/explain-errors)



To enable and activate Gemini in Colab Enterprise features, see [Set up Gemini in Colab Enterprise](/gemini/docs/colab/set-up-gemini).

## April 21, 2025

Feature

**The notebook gallery is now available.**

The notebook gallery is a curated collection of notebooks to help you get started using Colab Enterprise. This collection consists of ready-to-use templates and examples to make it easier to learn new techniques, understand best practices, and get projects started quickly. Browse the notebooks by category or use the search bar to find a notebook that helps you get started. See the [notebook gallery](https://console.cloud.google.com/vertex-ai/colab/notebook-gallery).

## March 31, 2025

Feature

[Preview](https://cloud.google.com/products#product-launch-stages): You can switch to a default runtime with GPUs by using a button in your Colab Enterprise notebook. To enable a default runtime with GPUs for your users, see [Enable default runtimes with GPUs](/colab/docs/default-runtimes-with-gpus).

## February 27, 2025

Feature

You can use Terraform resources to schedule notebook runs, and to manage runtimes and runtime templates. To learn more, see the following:

  * [Schedule a notebook run](/colab/docs/schedule-notebook-run#run_notebook_once-terraform)
  * [Create a runtime](/colab/docs/create-runtime#colab-create-runtime-terraform)
  * [Create a runtime template](/colab/docs/create-runtime-template#colab-create-runtime-template-terraform)



## December 10, 2024

Feature

Gemini in Colab Enterprise, which is a product in the Gemini for Google Cloud portfolio, now includes error fixing in [Preview](https://cloud.google.com/products/#product-launch-stages). Gemini in Colab Enterprise can suggest fixes when your code produces errors. For more information, see [Fix errors](/colab/docs/use-code-completion#fix-errors).

To enable and activate Gemini in Colab Enterprise features, see [Set up Gemini in Colab Enterprise](/gemini/docs/colab/set-up-gemini).

## October 25, 2024

Feature

Colab Enterprise is now available in the following regions:

  * Hamina, Finland (`europe-north1`)
  * Milan, Italy (`europe-west8`)
  * Tel Aviv, Israel (`me-west1`)
  * Warsaw, Poland (`europe-central2`)



See [Colab Enterprise locations](/colab/docs/locations).

## October 03, 2024

Feature

Gemini in Colab Enterprise, which is a product in the Gemini for Google Cloud portfolio, is [generally available](https://cloud.google.com/products/#product-launch-stages). Gemini in Colab Enterprise helps you write code by suggesting code as you type. You can also use the Help me code tool to generate code from a description of what you want.

Gemini in Colab Enterprise is available to try at no cost through December 31, 2024.

To learn how to enable and activate Gemini in Colab Enterprise features, see [Set up Gemini in Colab Enterprise](/gemini/docs/colab/set-up-gemini).

## September 23, 2024

Feature

You can now use customer-managed encryption keys (CMEK) to protect notebooks in Colab Enterprise.

For more information, see [Use customer-managed encryption keys](/colab/docs/cmek).

## August 14, 2024

Feature

The notebook scheduler is now [generally available](https://cloud.google.com/products/#product-launch-stages). See [Schedule a notebook run](/colab/docs/schedule-notebook-run).

## August 05, 2024

Fixed

Fixed an issue in which users weren't able to access the Colab Enterprise UI when Colab Service Status was **OFF for everyone** in Google Workspace.

## July 16, 2024

Change

All Colab Enterprise runtimes are automatically configured with a 100 GiB boot disk in addition to the disk specified in the runtime template. Starting July 16, 2024, the boot disk of a newly created Colab Enterprise runtime automatically defaults to an SSD Persistent Disk. Previously, the boot disk default was a Standard Persistent Disk. 

Because of this change, default boot disks of Colab Enterprise runtimes are billed as SSD Persistent Disks instead of Standard Persistent Disks. For more information, see [Colab Enterprise pricing](https://cloud.google.com/colab/pricing).

## June 17, 2024

Feature

You can now use customer-managed encryption keys (CMEK) to protect runtimes in Colab Enterprise. Using CMEK for notebook files isn't currently supported.

For more information, see [Use customer-managed encryption keys for runtimes](/colab/docs/cmek).

## June 10, 2024

Feature

Gemini in Colab Enterprise, which is a product in the Gemini for Google Cloud portfolio, is available in [Preview](https://cloud.google.com/products/#product-launch-stages). Gemini in Colab Enterprise helps you write code by suggesting code as you type. You can also use the **Help me code** tool to generate code from a description of what you want.

To learn how to enable and activate Gemini in Colab Enterprise features, see [Set up Gemini in Colab Enterprise](/gemini/docs/colab/set-up-gemini).

Feature

The notebook scheduler is now available in [Preview](https://cloud.google.com/products/#product-launch-stages). You can schedule a notebook to run immediately one time, or on a recurring schedule.

For more information, see [Schedule a notebook run](/colab/docs/schedule-notebook-run).

## February 27, 2024

Feature

VPC Service Controls has [general availability](https://cloud.google.com/products#product-launch-stages) support in Colab Enterprise.

For more information, see [Use VPC Service Controls](/colab/docs/service-controls).

## October 11, 2023

Feature

Colab Enterprise is now generally available ([GA](https://cloud.google.com/products/#product-launch-stages)). Colab Enterprise combines the popular collaborative features of Colaboratory with the security and compliance capabilities of Google Cloud. Colab Enterprise includes:

  * Sharing and collaborating functionality, with IAM access control.
  * Google-managed compute and runtime provisioning, with configurable [runtime templates](/colab/docs/create-runtime-template).
  * Integrations with Vertex AI and [BigQuery](/bigquery/docs/explore-data-colab).
  * Inline code completion with [Duet AI](/duet-ai/docs/overview) ([Preview](https://cloud.google.com/products/#product-launch-stages)) assistance.
  * End-user credential authentication for running your notebook code.
  * [Idle shutdown](/colab/docs/idle-shutdown) for runtimes ([Experimental](https://cloud.google.com/products/#product-launch-stages)).



To get started, see [Introduction to Colab Enterprise](/colab/docs/introduction) or [create a notebook](/colab/docs/create-console-quickstart) and start coding.

## August 29, 2023

Feature

Colab Enterprise is now available in [Preview](https://cloud.google.com/products/#product-launch-stages). Colab Enterprise combines the popular collaborative features of Colaboratory with the security and compliance capabilities of Google Cloud. Colab Enterprise includes:

  * Sharing and collaborating functionality, with IAM access control.
  * Google-managed compute and runtime provisioning, with configurable runtime templates.
  * Integrations with Vertex AI and BigQuery.
  * Inline code completion with [Duet AI](/duet-ai/docs/overview) assistance.
  * End-user credential authentication for running your notebook code.



To get started, see [Introduction to Colab Enterprise](/colab/docs/introduction) or [create a notebook](/colab/docs/create-console-quickstart) and start coding.

Send feedback 

Except as otherwise noted, the content of this page is licensed under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/), and code samples are licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). For details, see the [Google Developers Site Policies](https://developers.google.com/site-policies). Java is a registered trademark of Oracle and/or its affiliates.

Last updated 2026-02-02 UTC.

Need to tell us more?  [[["Easy to understand","easyToUnderstand","thumb-up"],["Solved my problem","solvedMyProblem","thumb-up"],["Other","otherUp","thumb-up"]],[["Hard to understand","hardToUnderstand","thumb-down"],["Incorrect information or sample code","incorrectInformationOrSampleCode","thumb-down"],["Missing the information/samples I need","missingTheInformationSamplesINeed","thumb-down"],["Other","otherDown","thumb-down"]],["Last updated 2026-02-02 UTC."],[],[]] 

  * ### Products and pricing

    * [ See all products ](//cloud.google.com/products/)
    * [ Google Cloud pricing ](//cloud.google.com/pricing/)
    * [ Google Cloud Marketplace ](//cloud.google.com/marketplace/)
    * [ Contact sales ](//cloud.google.com/contact/)
  * ### Support

    * [ Community forums ](//discuss.google.dev/c/google-cloud/14/)
    * [ Support ](//cloud.google.com/support-hub/)
    * [ Release Notes ](//docs.cloud.google.com/release-notes)
    * [ System status ](//status.cloud.google.com)
  * ### Resources

    * [ GitHub ](//github.com/googlecloudPlatform/)
    * [ Getting Started with Google Cloud ](/docs/get-started/)
    * [ Code samples ](/docs/samples)
    * [ Cloud Architecture Center ](/architecture/)
    * [ Training and Certification ](//cloud.google.com/learn/training/)
  * ### Engage

    * [ Blog ](//cloud.google.com/blog/)
    * [ Events ](//cloud.google.com/events/)
    * [ X (Twitter) ](//x.com/googlecloud)
    * [ Google Cloud on YouTube ](//www.youtube.com/googlecloud)
    * [ Google Cloud Tech on YouTube ](//www.youtube.com/googlecloudplatform)



  * [ About Google ](//about.google/)
  * [ Privacy ](//policies.google.com/privacy)
  * [ Site terms ](//policies.google.com/terms?hl=en)
  * [ Google Cloud terms ](//cloud.google.com/product-terms)
  * Manage cookies 
  * [ Our third decade of climate action: join us ](//cloud.google.com/sustainability)
  * Sign up for the Google Cloud newsletter [ Subscribe ](//cloud.google.com/newsletter/)



  * English
  * Deutsch
  * Español – América Latina
  * Français
  * Português – Brasil
  * 中文 – 简体
  * 日本語
  * 한국어


