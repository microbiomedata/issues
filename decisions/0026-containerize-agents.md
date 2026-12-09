---
# Update these YAML values so they describe this decision. Delete the leading `→` characters.
status: → proposed | rejected | accepted | deprecated | … | superseded by [ADR-00XX](./0001-improve-connection-between-home-page-and-products.md)
date: → YYYY-MM-DD indicating when the decision was last updated
deciders: →  Olivia, Montana
consulted: → Eric, Patrick, Kevin Fox (EMSL)
informed: → AI squad
---
# Agent containerization

## Context and Problem Statement

We are developing agents built with the Claude Agent SDK for user facing, prod features. We have an agentic process for metadata mapping and for the suggestor tool, with plans for an agentic chat capability. The agent(s) take in submission data and user-submitted CSVs. Skills direct the agent(s) to run our code (through a CLI), but we cannot stop it from writing and running its own, arbitrary code. The agent calls Claude through GCP Vertex AI.

Individual users sign up and create submissions/sessions under their own account. For the suggestor tool, they can share a submission with specific other users and grant them edit permission. A session must only ever reach the submission it was opened for, with the permissions of the user who opened it. It must never reach anyone else's or any other submission’s data. Same with metadata mapper sessions  

Our environment holds sensitive credentials: GCP service account credentials (including the one used to call Vertex AI), Langfuse credentials and database credentials. Concurrency is currently estimated to be less than 100 sessions.

How do we run the agent so that a misbehaving or manipulated session cannot read our credentials, reach other users' data, or disrupt other users' sessions?

Storing data in a database instead of on a local disk does not answer this. Isolation will decide what the agent can touch. Because the agent can run arbitrary commands, it can touch anything its container can reach: credentials, other sessions' files, internal services and the network.

<!-- This is an optional element. Feel free to remove. -->
## Decision Drivers

* Untrusted code execution: the agent runs commands and processes user-provided data that could contain hidden instructions (prompt injection).
* Per-user, per-submission data isolation: a session can reach only the submission it was opened for, and only with its user's permissions. This includes shared submissions.
* Credential protection: GCP service account, Langfuse and database credentials must never be readable by agent-run code.
* Resource isolation: one runaway session must not slow down or crash others.
* Cost for compute time/infra: start simple, pay little when no one is using it.
* Cost for engineering time: developing expertise (feature development and hosting); building, testing, and maintaining the system; supporting developers and end users.
* Fits into our stack: Python, GCP, Kubernetes, model access through Vertex AI.
* Support both one-shot jobs (metadata mapper, suggestions) and chat with resumes/resuming.
* Testable locally before deploying.

## Considered Options

* Option 1: One shared long-running container serving all users
* Option 2: Shared container with nono sandboxing each session
* Option 3: One isolated, temporary container per session on GKE Autopilot with gVisor, managed by a separate control service
* Option 4: 3rd party managed sandbox platform (E2B, Daytona, Modal, Northflank, or Claude Managed Agents)
* Option 5: On-demand containers via Google Cloud Run
* Option 6:  Agent Substrate
* Option 7: Opensandbox
* Option 8: Agent Compute Engine (ACE, managed Google service) – is this different from Google Agent Engine?
on prem options?
* Lbnl on prem or pnnl on prem?
* American Science Cloud… whatever that is?
* E2B (an AI infrastructure startup). Their hosted free plan supports 20 concurrent sandboxes. 100 concurrent could cost $300/mo. https://e2b.dev/pricing (see also https://scihub101.com/ai/what-is-e2b-sandbox-explained ). They also have a self-hosted option: https://github.com/e2b-dev/runtime/blob/main/embed/kubernetes/README.md#install


## Decision Outcome

Chosen option: "{title of option 1}", because
{justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force {force} | … | comes out best (see below)}.

<!-- This is an optional element. Feel free to remove. -->
### Consequences

* Good, because {positive consequence, e.g., improvement of one or more desired qualities, …}
* Bad, because {negative consequence, e.g., compromising one or more desired qualities, …}
* … <!-- numbers of consequences can vary -->

<!-- This is an optional element. Feel free to remove. -->
## Validation

{describe how the implementation of/compliance with the ADR is validated. E.g., by a review or an ArchUnit test}

<!-- This is an optional element. Feel free to remove. -->
## Pros and Cons of the Options

### {title of option 1}

<!-- This is an optional element. Feel free to remove. -->
{example | description | pointer to more information | …}

* Good, because {argument a}
* Good, because {argument b}
<!-- use "neutral" if the given argument weights neither for good nor bad -->
* Neutral, because {argument c}
* Bad, because {argument d}
* … <!-- numbers of pros and cons can vary -->

### {title of other option}

{example | description | pointer to more information | …}

* Good, because {argument a}
* Good, because {argument b}
* Neutral, because {argument c}
* Bad, because {argument d}
* …

<!-- This is an optional element. Feel free to remove. -->
## More Information

{You might want to provide additional evidence/confidence for the decision outcome here and/or
 document the team agreement on the decision and/or
 define when this decision when and how the decision should be realized and if/when it should be re-visited and/or
 how the decision is validated.
 Links to other decisions and resources might here appear as well.}
