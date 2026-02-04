[//]: # (Source: https://cloud.google.com/colab/docs/reference)
[//]: # (Synced: 2026-02-04T19:53:13Z)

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

  * [Overview](/colab/docs/reference)
  * [Authenticate to Colab Enterprise](/colab/docs/authentication)
  * gcloud CLI reference

    * [gcloud colab](/sdk/gcloud/reference/colab)
    * [gcloud beta colab](/sdk/gcloud/reference/beta/colab)

  * [REST API reference](/colab/docs/reference/rest)
  * [RPC API reference](/colab/docs/reference/rpc)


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
  * [ Reference ](https://docs.cloud.google.com/colab/docs/reference)



Send feedback  Stay organized with collections  Save and categorize content based on your preferences. 

# Vertex AI API usage overview

You can interact with Colab Enterprise by using the Vertex AI API. This guide provides an overview of using the Vertex AI API and its reference documentation. To learn more, see the [Vertex AI reference documentation](/vertex-ai/docs/reference). 

##  REST, gRPC, and client libraries 

You can access the API via REST, gRPC, or one of the provided client libraries (built on gRPC). 

### Client libraries

Google provides [client libraries](/vertex-ai/docs/start/client-libraries) for many popular languages to access this API. If your desired programming language is supported by the client libraries, you should use this option. 

Pros | Cons  
---|---  
Maintained by Google.   
Built-in [authentication](/docs/authentication).   
Built-in retries.   
Idiomatic for each language.   
Efficient [protocol buffer](https://developers.google.com/protocol-buffers) HTTP request body.  |  Not available for all programming languages.   
  
### REST

This API supports [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). See the [REST reference](/vertex-ai/docs/reference/rest) for this API. Also see [How to call Google APIs: REST edition](https://googleapis.github.io/HowToREST). 

Pros | Cons  
---|---  
Simple JSON interface.   
Well supported by many Google and third-party tools and libraries.  |  You must build your own client.   
You must [implement authentication](https://developers.google.com/identity/protocols/OAuth2).   
You must implement retries.   
Less efficient JSON HTTP request body.   
REST streaming is not supported by this API.   
  
### gRPC

This API supports [gRPC](https://grpc.io/). See the [RPC reference](/vertex-ai/docs/reference/rpc) for this API, which provides a generic description of the types, methods, and fields generated for a gRPC library. Also see [How to call Google APIs: RPC edition](https://googleapis.github.io/HowToRPC.html). 

Pros | Cons  
---|---  
Supports [many programming languages](https://grpc.io/docs/reference/).   
Efficient [protocol buffer](https://developers.google.com/protocol-buffers) HTTP request body.  |  You must generate your own client from Google-supplied protocol buffers.   
You must [implement authentication](https://grpc.io/docs/guides/auth.html).   
You must implement retries.   
  
## Type, method, and field names

Depending on whether you are using client libraries, REST, or gRPC, the type, method, and field names for the API vary somewhat: 

  * REST is arranged by resource hierarchies and their methods. 
  * Client libraries and gRPC are arranged by services and their methods. 
  * REST field names use camel case, though the API service will accept either camel case or snake case. 
  * gRPC field names use snake case. 
  * Client library field names use either title case, camel case or snake case, depending on which name is idiomatic for the language. 



## Protocol buffers

Whether you are using client libraries, REST, or gRPC, the underlying service is defined using [protocol buffers](https://developers.google.com/protocol-buffers). In particular, the service uses [proto3](https://developers.google.com/protocol-buffers/docs/proto3). 

When calling the API, some request or response fields can require a basic understanding of [protocol buffer well-known types](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf). 

In addition, when calling the REST API, the [default value](https://developers.google.com/protocol-buffers/docs/proto3#default) behavior for protocol buffers may result in missing fields in a JSON response. These fields are simply set to the default value, so they are not included in the response. 

## API versions

The following API versions are available: 

  * **v1** : Stable.
  * **v1beta1** : Supports latest preview features.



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


