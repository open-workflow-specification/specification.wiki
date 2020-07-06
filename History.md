# History

Serverless Workflow started as a subgroup of the [CNCF Serverless WG](https://www.github.com/cncf/wg-serverless), which is known for the famous [Serverless Whitepaper](https://github.com/cncf/wg-serverless/tree/master/whitepapers/serverless-overview), the [landscape](https://landscape.cncf.io/format=serverless) as well as the [CloudEvents specification](https://www.cloudevents.io) and accessory SDKs.

> Serverless computing refers to a new model of cloud native computing, enabled by architectures that do not require server management to build and run applications. The landscape illustrates a finer-grained deployment model where applications, bundled as one or more functions, are uploaded to a platform and then executed, scaled, and billed in response to the exact demand needed at the moment. [Serverless Landscape](https://landscape.cncf.io/format=serverless)

Composition of independent, modular functions requires Serverless platform support. Without platform support for orchestration, the composition suffers from a trilemma [[1]](#1), i.e. an application developer that can only upload and invoke serverless functions would have to accept either of the following downsides. The self-made composition may suffer from (1) double billing, in which an orchestrating function actively waits on results of called functions while both functions are concurrently billed. This could be avoided by chaining functions, i.e. each function knows which one to call next. But then, (2) a function can no longer be simply substituted by another (without adapting its code). Lastly, one could take the code of composed functions and build a single super-function, but then the individual functions would no longer be treated as (3) black-box components.

Supposedly only the platform can solve the developer’s trilemma by explicit support for function composition. Existing serverless platforms provide varying solutions [[2]](#2), the majority of which adopts a domain-specific model to describe the flow of Serverless function invocations. The model-driven approach (cmp. [[3]](#3)) separates the detailed business logic in functions and solves the composition of functions (or orchestration of function invocations) in a domain-specific modelling language. The model-driven approach has advantages that help to cope with a higher level of application complexity, e.g. the use of a notation allows graphical tools to visualize and edit the model as well as communication and involvement between stakeholders of the use case.

For Serverless functions, Amazon [[4]](#4) and OpenWhisk [[5]](#5) have pioneered the design of a Serverless workflow model that is specifically designed to orchestrate Serverless function invocations (in concertation with other platform services). These are generic attempts to model Serverless function composition, but they are specific to the supporting Serverless execution platform. Besides such generic attempts, there are application-specific attempts to model workflows of Serverless function executions, e.g. CI/CD (Tekton [[6]](#6)), AIML (KubeFlow Pipelines [[7]]). The terminology largely varies, even among the generic models. The idea of composing function invocations involves using the result of one function/action/step as the input to another invocation, so some models consider it a pipeline of stages. As the model also describes sequential executions of work items, it can be considered a workflow of tasks.

The work of the Serverless Workflow group is trying to capture the different views and to establish a common model terminology to create a commonly understood model language.

This Serverless Workflow sub-group has been kicked off in July 2018 with a proposal [[8]](#8) to model Serverless function composition as workflows and started an initial model draft [[9]](#9) used by Huawei™ (FunctionGraph [[10]](#10)), which shares many similarities with Amazon Step Functions (Amazon States Language [[4]](#4)). The specification is continuously evolving in pursue of its goals.

## References

* <a id="1">[1]</a> [The serverless trilemma: function composition for serverless computing](https://dl.acm.org/doi/10.1145/3133850.3133855)
* <a id="2">[2]</a> [Serverless Workflow References](https://github.com/cncf/wg-serverless-workflow/tree/master/specification/references)
* <a id="3">[3]</a> [Model-Driven Development](https://en.wikipedia.org/wiki/Model-driven_development)
* <a id="4">[4]</a> [Amazon States Language, 2016](https://states-language.net/)
* <a id="5">[5]</a> [OpenWhisk Action Sequences, 2016](https://github.com/apache/openwhisk/blob/master/docs/actions.md#creating-action-sequences)
* <a id="6">[6]</a> [Tekton](https://tekton.dev/docs/)
* <a id="7">[7]</a> [KubeFlow Pipelines](https://master.kubeflow.org/docs/pipelines/overview/pipelines-overview/)
* <a id="8">[8]</a> [Initial workflow proposal (created 7th Jun 2018)](https://docs.google.com/document/d/107huVgYyt6JC4gW85DuJ9LDC9Sj8mcCGEqk0m64nhm4/edit#heading=h.rquq86w43n04)
* <a id="9">[9]</a> [Original WG Serverless Function Workflow Design Document (created 15th Jun 2018)](https://docs.google.com/document/d/1868EGE17nlp-rnkiDDPNF-0onc0VT6wGIOCeMXaknxY/edit)
* <a id="10">[10]</a> [Huawei FunctionGraph](https://support.huaweicloud.com/en-us/usermanual-functiongraph/functiongraph_01_0102.html)