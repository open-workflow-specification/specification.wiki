# Terminology

The Serverless Workflow language uses states, actions and transitions to model workflows. This is attributed to the control flow and workflow data perspective

## Flow control

There’s currently no common terminology for a serverless workflow model. For instance, **Tekton** describes a *pipeline* of *tasks* (which is actually a task graph) whereby each task consists of *steps*, **KUDO** describes *phases of steps* whereby a *step* executes a *task*, **ASL** defines a *DAG of states* in which special *task states* may execute a resource and other states allow nesting to organize parallel execution or data modification. **Argo Workflow** also uses nesting to organize *container jobs* with different constructs: *steps* of parallel and sequential order or *DAGs of tasks*. **Brigade** adopts the shell terminology and allows *scripts* to control *groups of jobs*.

The used terminologies mix [pipelines](https://en.wikipedia.org/wiki/Pipeline_(computing)), [task graphs](https://patterns.eecs.berkeley.edu/?page_id=609)/[control flow graphs](https://en.wikipedia.org/wiki/Control-flow_graph) and [state charts](https://en.wikipedia.org/wiki/UML_state_machine), each of which are different patterns. Some of the concepts are discussed below.

### Control perspective - State vs. Task vs. Step vs. Stage vs. Event-driven

**States** are used in the original proposal of this spec which adopted Amazon States Language that, [despite it being sold as a state machine](https://www.youtube.com/watch?v=75MRve4nv8s), is rather a flow chart than a state machine. It uses the term “state” because it borrows its semantics for the control flow: a single execution of the program can only be in one state at a time. Concurrent execution can only be achieved through nesting, i.e. the program enters a parallel state that executes its sub-flows (branches) independently but awaits termination of all branches before transitioning to the next state. Workflow data is passed by value, i.e. concurrent tasks each get a copy of the input, and outputs are collated unless instructed otherwise.

**Tasks** are typically organized as parallel and sequential executions using a graph to express their dependencies. The concurrency of task execution is only restricted by the dependencies modeled among them or by synchronization points (grouping into phases or stages). Without these synchronization points that merge outputs or strings of execution, there is no common workflow context/data (program state).

**Steps** are accepted to be a sequential series of executions. Like a Tekton task that consists of several steps, or like walking, each step follows the next.

**Stages** (or phases) are known from pipelining systems and describe linear sections of the program. Pipelines are typically data-driven, so the output of a stage serves as the input of the next, i.e. pipelines are usually synchronous with data moving from task to task in lockstep. However within a stage, the execution is not restricted, e.g. Tekton allows task graphs, i.e. parallel execution can occur. Before transitioning to the next stage however, all executions need to be terminated and the data is selected that should be carried over to the next stage.

Control patterns can also be studied in more detail. An exhaustive list of patterns has been systematically reviewed by van der Aalst et al. and can be browsed at the [Workflow Patterns Initiative](http://www.workflowpatterns.com/patterns/control/).

### Data perspective - Workflow Data

When considering a workflow execution as the execution of a program, its program state would be the position in the workflow as well as the program data. The workflow language should allow to control of how data are communicated, shared or accessed by different states of the program.

In the stateflow model (as in ASL), data access and control is simultaneously passed from state to state (cmp [Integrated Control and Data Channels](http://www.workflowpatterns.com/patterns/data/internal/wdp9.php)). That is similar to data flows or the data-driven pipeline pattern, which passes the data along the chain of processing.

Some frameworks allow to specify data stores in addition to workflow data, so that the business logic (steps, tasks) may access data outside the workflow definition. E.g. in Tekton, some of the pipeline resources allow tasks to have their steps operate on shared data. This requires the task developer to ensure access to shared data is synchronized by the tasks (when running concurrently), so it is desirable to have some sort of assurance that accesses aren’t conflicting and produce the correct result. In task graphs, the task dependencies need to be structured by the developer such that access to the same data is serialized.

The Serverless Workflow specification does not manage data outside the scope of the workflow orchestration. State data is implicitly passed with the control, i.e. the output of one state serves as the input to the next. States can be nested, but a workflow can't be in two states at the same time. Concurrency only allowed within special state types. In this case, each branch starts with a replica of the state data and the developer is required to explicitly define how branch outputs would be merged (or collated).

