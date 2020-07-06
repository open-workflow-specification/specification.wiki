# Serverless Whitepaper Precursor

The notion of event-driven Serverless workflows has been identified in the Serverless Whitepaper ([Workflow related requirements](https://github.com/cncf/wg-serverless/tree/master/whitepapers/serverless-overview#function-requirements).

* Functions may be invoked as part of a workflow, where the result of the function is a trigger of another function
* A function can be triggered by an event or an "and/or combination of events"
* One event could trigger multiple functions executed in sequence or parallel
* "and/or combination of events" could trigger m functions running in sequence or parallel or branching
* In the middle of the workflow, different events or function results might be received, which would trigger branching to different functions
* Part or all of a function’s result needs to be passed as input to another function
* Functions may require a mechanism for long-lasting bindings with underlying platform services, which may be cross function invocations or function could be short lived.

In Serverless computing, coupling of two functions needs to be very lose to allow the first function to terminate as the second function starts processing as the idea is to block resources only for active computation and not for waiting. Hence, events ([CloudEvents](https://www.cloudevents.io)) could be used to trigger functions. As the CloudEvents Primer states, "events are commonly used in server-side code to connect disparate systems where the change of state in one system causes code to execute in another". The current eventing model proposed in the [CloudEvents specification](https://github.com/cloudevents/spec/blob/master/spec.md#terminology) suggests event producers and consumers are connected through arbitrary event routing and work in progress suggests this may be orchestrated through [managing subscriptions](https://github.com/cloudevents/spec/blob/master/subscriptions-api.md). In its simplest form, the intermediary takes the role of an orchestrator, but with functionality limited to content routing.

A workflow however comprises more than dispatching events from producers to consumers. To design meaningful workflows out of reusable business logic, the inputs and outputs of functions may require adaptation in order to serve their purpose. To support branching (split and merge), intermediate functions would need to be scripted that perform the necessary split/merge operations on event streams. In a purely event-driven model, the realization of a workflow requires additional functions that perform the data adaptation.

Workflow models typically allow to design simple input/output adaptations as part of the workflow description. The Serverless Workflow specification designs such a workflow language that is specifically tailored to Serverless applications with the following goals:

* Facilitate Serverless Workflow portability across different vendor platforms
* Be completely vendor neutral
* Support both stateless and stateful Serverless Workflow orchestration
* Define a light-weight and powerful Serverless Workflow model

