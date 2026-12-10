---
status: proposed
date: 2026-10-21
deciders: Olivia, Montana, Alicia
consulted: Eric, Patrick, Kevin Fox (EMSL), Tim Boe (EMSL), Derek Lilienthal (PNNL-Research computing)
informed: AI squad
---
# Agent Sandboxing

## Context and Problem Statement

We are building AI agents that we think will make it easier for people to submit metadata to NMDC. The AI agents will come into play when people use certain features of the Submission Portal. AI agents are dynamic computer programs that can access large language models (LLMs) and do other things. As a team, this would be our first time deploying AI agents to our production environment. We want to make sure we deploy and operate them in a prudent manner, with considerations of cost, security, privacy, maintenance, and more.

We are building the AI agents using the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview). The LLM that we currently have the agents accessing is Anthropic's [Claude](https://claude.com/), which they access via the Google Cloud [Vertex AI](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/appliance/apis/service/vertex-ai/vertex-ai-api-overview#client_libraries).

We currently have an agentic process for the **[metadata mapper](https://github.com/microbiomedata/nmdc-metadata-suggestor-ai-tool/tree/main/src/nmdc_metadata_suggestor_ai_tool/metadata_mapper)** and for the **[metadata suggestor tool](https://github.com/microbiomedata/nmdc-metadata-suggestor-ai-tool)**. We are planning to also introduce an agentic chat feature. The underlying agent (or agents) will take in submission data and other data.

While agent [skills](https://agentskills.io/home) can be used to influence the behavior of the agent, they are insufficient for preventing the agent from doing other things. The latter includes writing and running arbitrary computer programs, sending data to arbitrary servers, and incurring monetary costs by excessively accessing third-party LLMs.

**Access:** Individual Submission Portal users can create submissions under their own user accounts, and can also share those submissions with other users, granting them "Edit" access to them. An agentic [session](https://code.claude.com/docs/en/agent-sdk/sessions) must only ever access the submission it was initiated for, and only with the permissions of the user who initiated the session. It must never access any other submissions.

**Security:** Our production environment contains some sensitive values: GCP service account credentials (including for the service account used to access [Vertex AI](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/application/ao-user/vertex-ai-overview)), [Langfuse](https://langfuse.com/) credentials, and database credentials.

**Concurrency**: Concurrency is currently estimated to be fewer than 100 sessions at any time.

It is in this context that we ask ourselves: How will we run the agent so that a misbehaving or manipulated session cannot exfiltrate credentials, reach other users' data, interfere with other users' sessions, etc.?

## Decision Drivers

* Untrusted code execution: the agent runs commands and processes user-provided data that could contain hidden instructions (prompt injection).
* Per-user, per-submission data isolation: a session can reach only the submission it was opened for, and only with its user's permissions. This includes shared submissions.
* Credential protection: GCP service account, Langfuse and database credentials must never be readable by agent-run code.
* Resource isolation: one runaway session must not slow down or crash others.
* Cost for compute time/infra: start simple, pay little when no one is using it.
* Cost for engineering time: developing expertise (feature development and hosting); building, testing, and maintaining the system; supporting developers and end users.
* Fits into our stack: Python, GCP, model access through Vertex AI.
* Support both one-shot jobs (metadata mapper, suggestions) and chat with resumes/resuming.
* Testable locally before deploying.

## Considered Options

* Option 1: One shared long-running container serving all users
* Option 2: Shared container with nono sandboxing each session
* Option 3: One isolated, temporary container per session on GKE Autopilot with gVisor, managed by a separate control service
* Option 4: 3rd party managed sandbox platform (Daytona, Modal, Northflank, Claude Managed Agents; see Option 10 for E2B Cloud/BYOC)
* Option 5: On-demand containers via Google Cloud Run
* Option 6: Agent Substrate
* Option 7: OpenSandbox
* Option 8: Agent Compute Engine (ACE, managed Google service)
* Option 9: E2B Embed (self-hosted on GCP VM)
* Option 10: E2B Cloud and E2B BYOC
* Option 11: On-prem options (LBNL, PNNL, American Science Cloud)

## Decision Outcome

Chosen option: "Option 9: E2B Embed (self-hosted on GCP VM)", because it provides the best balance of strong session isolation, engineering effort, data residency, and cost.

E2B Embed lets us run isolated agent sandboxes inside our own GCP infrastructure on a Compute Engine VM without building and maintaining custom container orchestration from scratch (Option 3). Compared to E2B's managed tiers, it keeps all user submission data inside our GCP environment (unlike E2B Cloud) and avoids prohibitive licensing costs (E2B BYOC starts at a $90k/year minimum). Compared to other open-source options (Agent Substrate, OpenSandbox), E2B Embed is easier to manage and more feature-rich out of the box, without waiting on pre-1.0 or unreleased Google offerings (Substrate, ACE).

### Key Design Choices and Open Architecture Items

* **Self-hosted sandbox runtime on a GCP VM (with nested virtualization):** E2B Embed requires nested virtualization to run microVM sandboxes, so it is deployed on a Compute Engine VM with nested virtualization enabled (rather than GKE Autopilot). This keeps all user data, CSVs, and agent execution inside our GCP project.
* **Per-session isolation:** Each metadata mapping job, suggestor run, or chat session runs in its own isolated microVM sandbox, preventing cross-user data access and resource contention.
* **Credential protection and model/observability access (in progress):** Because E2B Embed does not include E2B's built-in proxy management, we cannot rely on E2B to inject or hide credentials automatically. Our planned approach is a combination of **short-lived, scoped API keys** and/or **our own lightweight proxy/control service** to keep GCP service account, Vertex AI, Langfuse, and database credentials out of agent-accessible sandboxes.
* **Application-enforced permissions:** Our backend continues to handle user authentication and per-submission authorization checks (including shared submissions) on every request so revoked access takes effect immediately.

### Consequences

* Good, because user data and submission files never leave our GCP infrastructure.
* Good, because we get strong hardware-level per-session isolation (microVMs with separate kernels, filesystems, and resource boundaries) without building and maintaining our own Kubernetes pod lifecycle and cleanup orchestration.
* Good, because it avoids the $90k/year minimum cost of E2B BYOC while also reducing the ongoing engineering and staffing overhead of DIY orchestration (Option 3).
* Good, because E2B Embed is more mature, easier to manage, and more feature-rich than competing open-source options (OpenSandbox, Agent Substrate).
* Good, because it supports both one-shot jobs (metadata mapper, suggestor) and stateful/resumable workflows needed for future agentic chat.
* Bad, because E2B Embed does not include E2B's built-in proxy management, so we must design and maintain our own credential-isolation layer (scoped API keys and/or a custom proxy for Vertex AI and Langfuse).
* Bad, because E2B Embed requires nested virtualization, which prevents running it on GKE Autopilot and constrains us to specific GCP Compute Engine VM machine families—meaning we must manage VM lifecycle, patching, and scaling ourselves and pay baseline VM cost even when idle.
* Bad, because we take on a dependency on E2B's open-source/embed runtime, which could diverge in features from their paid Cloud/BYOC offerings over time.
* Neutral, because we still need to verify local development ergonomics and confirm VM sizing/scaling characteristics for our <100 concurrent session target during the proof of concept.

## Validation

Implementation and compliance with this ADR will be validated through a proof of concept (PoC) and security review before production rollout:

* **Deployment & stack fit:** Deploy E2B Embed on a GCP VM (and confirm local dev/testing workflow) and verify Claude Agent SDK execution against GCP Vertex AI.
* **Multi-user isolation test:** Run concurrent sessions for multiple users and verify that a session cannot read another user's files, environment, or submission data—including verifying that revoked submission sharing takes effect immediately.
* **Credential isolation check:** Attempt to exfiltrate GCP service account, Vertex AI, Langfuse, and database credentials from arbitrary code executed inside a sandbox, confirming that real secrets are unreachable (via scoped keys and/or our proxy).
* **Network & resource limits:** Verify egress restrictions (no unauthorized internet, GCE metadata server, or direct database access) and confirm that a runaway CPU/memory process in one sandbox does not degrade other active sessions.
* **Lifecycle & chat resume:** Confirm one-shot job teardown/cleanup and verify session persistence/resume behavior for chat workloads.

## Pros and Cons of the Options

### Option 1: One shared long-running container

All users' agent sessions run together in one container.

* Good, because it is the simplest to deploy.
* Good, because there is no startup wait.
* Bad, because agent code can read every credential the container has, including GCP service account, Langfuse, and database credentials.
* Bad, because all sessions share one filesystem and network identity, so one user's session can read another's files.
* Bad, because there are no per-session resource limits, so one runaway session can crash everyone's.
* Bad, because using a database instead of local files does not fix any of this. The SDK also stores conversation history on local disk.

### Option 2: Shared container with nono per session

Each session runs inside a nono sandbox within one shared container.

* Good, because it is lightweight, with no per-session infrastructure.
* Good, because file access restrictions are enforced by the operating system and cannot be undone by the agent.
* Good, because it is useful as an extra layer inside Option 3.
* Bad, because all sessions still share one operating system kernel, which is a weaker boundary than recommended for untrusted code.
* Bad, because network restrictions require recent Linux kernels, which depends on our node setup.
* Bad, because the tool is young and its security review is still in progress.
* Bad, because it does not isolate CPU or memory between sessions without extra work.
* Bad, because shared credentials still need separate solutions.

### Option 3: Isolated container per session on GKE Autopilot with gVisor

One isolated, temporary container per session on GKE Autopilot with gVisor, managed by a separate control service.

* Good, because it gives strong isolation per session.
* Good, because it keeps all credentials out of agent code.
* Good, because it fits our GCP, Kubernetes, and Vertex AI setup, and Autopilot removes cluster management.
* Good, because it can be tested locally on a laptop Kubernetes cluster.
* Good, because the Kubernetes Agent Sandbox open-source project could replace parts of our control service later if it matures.
* Bad, because we build and maintain the orchestration ourselves (staffing, new expertise).
* Bad, because of the startup wait.
* Bad, because if using GKE Sandbox, it may tightly couple the functionality to GCP.

### Option 4: Managed sandbox platform (Daytona, Modal, Northflank, Claude Managed Agents)

* Good, because there is no orchestration to maintain, and isolation is provided.
* Good, because these platforms comfortably handle about 100 concurrent sessions.
* Good, because it remains a fallback if self-hosting proves costly.
* Bad, because it adds a vendor, a separate bill, and user data leaving GCP.
* Bad, because it may not fit our Vertex AI model access without extra integration work.
* Bad, because we would still need to handle credential protection and per-user permissions ourselves.
* Bad, because Claude Managed Agents is in beta and has compliance limitations that would need review.

### Option 5: On-demand containers via Google Cloud Run

* Good, because Google Cloud Run simplifies some things compared to GKE.
* Bad, because even if we can configure the containers to remain running between requests, Google doesn’t guarantee that traffic from a given user will be routed to the same container across requests.

### Option 6: Agent Substrate (open source, self-managed on GKE)

Google-backed open-source runtime for Kubernetes. Each agent runs in gVisor or a microVM. Idle agents are saved as snapshots (memory and files) and restored when the next request arrives.

* Good, because strong isolation is mandatory—every agent runs in gVisor or a Cloud Hypervisor microVM, and plain containers aren't supported.
* Good, because no secrets in the sandbox is built in—agents never hold API keys or cloud tokens, and an egress gateway adds credentials to approved outbound requests (replacing our planned LLM proxy).
* Good, because default-deny networking is built in—egress is limited to an allowlist, DNS is filtered, missing/failing policies fail closed, and the metadata server, Kubernetes API, and control plane are unreachable.
* Good, because only our app can reach the sandbox—inbound requests go through an authenticated router.
* Good, because idle handling and resume are built in—snapshot and restore takes under 400–500 ms, and 10–30x oversubscription means we pay mainly for active time.
* Good, because Claude Code is explicitly supported, including a multiplexing demo.
* Good, because it provides per-agent identity via short-lived SPIFFE certificates and JWTs.
* Good, because it is Google-backed, positioned as the GKE counterpart of ACE, Apache 2.0, runs in our existing cloud, and has no vendor fees.
* Good, because it supports OpenTelemetry, so traces can flow to our collector and Langfuse.
* Bad, because it is immature—pre-1.0, with no backward-compatibility guarantee, and maintainers describe it as "VERY young".
* Bad, because some security features are incomplete: quotas and anti-DoS limits, per-agent snapshot encryption, scrubbing data between scheduling cycles, network policies per atespace (Substrate's namespace equivalent), and actor-to-actor authorization.
* Bad, because it is heavy to operate—we'd run its API server, a node daemon (atelet), networking components, a Postgres state store, and OpenFGA.
* Bad, because of cluster requirements—it needs GKE 1.37+, or 1.36 with beta APIs and node pools recreated, and probably doesn't work on Autopilot (unverified).
* Bad, because it conflicts with the "nothing on disk" decision—snapshots store memory and files in GCS.
* Bad, because credential injection relies on TLS interception (MITM), so Claude Code must trust the gateway's CA.
* Bad, because one egress gateway is shared by all agents, so a failure there affects every agent.

### Option 7: OpenSandbox (open source, self-managed)

A general-purpose sandbox platform from the Agentic AI Foundation (AAIF), with a lifecycle server, Kubernetes custom resources, an in-sandbox execution daemon, and SDKs in several languages.

* Good, because it has a good developer experience—SDKs in Python, TypeScript, Java/Kotlin, C#, and Go, plus a CLI and an MCP server.
* Good, because it uses the same API for local and cluster—it runs on Docker for local development and on Kubernetes for deployment.
* Good, because it has built-in security features: per-sandbox egress policies, a unified ingress gateway, and a Credential Vault that keeps real credentials out of the sandbox.
* Good, because of fast warm pools—pre-warmed pods have configurable buffers (the project's self-reported benchmark shows 100 sandboxes in 0.92 s).
* Good, because of lifecycle controls: `expireTime` sets a hard lifetime, a Delete recycle strategy gives each session a clean pod, and pause/resume is available.
* Good, because it is compatible with "nothing on disk"—pause/resume is optional, so we can skip it.
* Good, because a Claude Code example is included.
* Good, because of supply-chain hygiene—release images are Cosign-signed with provenance attestations.
* Good, because it runs on generic Kubernetes with fewer cluster prerequisites than Substrate.
* Bad, because strong isolation isn't the default—gVisor, Kata, or Firecracker must be enabled and verified separately.
* Bad, because there are more components inside each sandbox—the execution daemon (`execd`) and a task executor run in every sandbox, and some tasks use `nsenter`, which may conflict with our hardening (non-root, dropped capabilities, read-only root filesystem).
* Bad, because the lifecycle server is a high-value target—it holds permissions to create pods, so its RBAC and authentication must be tightly locked down.
* Bad, because of pool limitations—volumes and network policy can't be set per request and must go in the pool template, and environment variables are delivered after allocation.
* Bad, because pause/resume saves files only (memory is lost except with the QEMU format), snapshots need a container registry we manage, and old images aren't cleaned up automatically.
* Bad, because unlike Substrate, we have to manually block access to the GCP metadata server (to prevent sandboxes from stealing host GCP tokens) and configure pod security hardening (non-root, read-only filesystem, dropped privileges) ourselves.
* Bad, because it is less tied to GKE and Google's governance tools.

### Option 8: Agent Compute Engine (ACE, managed Google service)

A managed microVM service built for agents. It already runs Gemini's agent workloads. It's announced but not yet available (preview "in the coming months").

* Good, because it offers the strongest isolation of the three—each agent gets a hardware-isolated Cloud Hypervisor microVM with its own kernel, running on Google's Titanium hardware.
* Good, because it is fully managed—no controllers, gateways, or node daemons for us to run.
* Good, because no secrets in the sandbox is built in—each agent has its own verified identity, uses short-lived credentials, and gets service credentials added outside the microVM.
* Good, because idle handling is built in—idle microVMs are paused and quickly restored from checkpoints.
* Good, because it integrates with Agent Gateway for observability, policy, and security checks, with token budgets and model routing planned for preview.
* Good, because it is proven at scale on Google's own Gemini workloads.
* Good, because it shares the same design as Substrate (microVM per agent, identity per agent, credential injection, snapshots), so an image built for Substrate should move to ACE with little change.
* Bad, because it is not available yet—no preview date, pricing, regions, or GA timeline.
* Bad, because Claude Code support isn't confirmed—the announcement names supported frameworks only for Substrate.
* Bad, because it uses persistent disk by default—each microVM gets its own Hyperdisk, which conflicts with "nothing on disk" unless it can be turned off.
* Bad, because integration details are unknown—how our app would route to agents, and how ACE connects to our GKE cluster and network.
* Bad, because the cost model is unknown.
* Bad, because it locks us into a managed Google service, unlike the two open-source options.
* Bad, because governance features may favor Gemini—we'd need to confirm that Agent Gateway token and routing controls work with Claude via the Anthropic API or Vertex.

### Option 9: E2B Embed (self-hosted on GCP VM) (chosen)

Self-hosted version of the E2B sandbox runtime deployed on a GCP Compute Engine VM with nested virtualization enabled (<https://github.com/e2b-dev/runtime>).

* Good, because all user data and agent execution stay on our own GCP infrastructure.
* Good, because it provides strong microVM per-session isolation and sandbox lifecycle management out of the box, avoiding the engineering overhead of building custom orchestration (Option 3).
* Good, because it avoids the $90k/year minimum vendor fee of E2B BYOC and per-sandbox markup of E2B Cloud.
* Good, because it is easier to manage and more feature-rich compared to other open-source alternatives (Agent Substrate, OpenSandbox).
* Good, because it fits our concurrency target (<100 sessions) and supports both one-shot jobs and future chat workflows.
* Bad, because it does not include E2B's built-in proxy management, so we must build our own solution for credential protection (scoped API keys and/or a custom proxy for Vertex AI, Langfuse, and DB access).
* Bad, because it requires nested virtualization, which rules out GKE Autopilot and limits us to specific GCP VM machine types—putting VM patching, scaling, and baseline idle costs on our team.
* Bad, because self-hosted/embed features may lag behind E2B's commercial Cloud and BYOC offerings.

### Option 10: E2B Cloud and E2B BYOC

Commercial hosted (Cloud) and Bring-Your-Own-Cloud (BYOC) offerings from E2B (<https://e2b.dev/pricing>; see also <https://scihub101.com/ai/what-is-e2b-sandbox-explained>). Cloud's free tier supports 20 concurrent sandboxes, with ~100 concurrent sandboxes estimated around $300/month.

* Good, because E2B manages the sandbox infrastructure and provides built-in features (such as proxy management) not available in E2B Embed.
* Good, because E2B Cloud has low initial compute cost for <100 concurrent sessions and fast time to start.
* Good, because E2B BYOC keeps data inside our own cloud account while offloading runtime management to E2B.
* Bad, because E2B Cloud sends user submission data outside our GCP environment to a third-party vendor.
* Bad, because E2B BYOC is prohibitively expensive, starting at a $90k/year minimum.
* Bad, because both options introduce vendor lock-in and ongoing commercial contract/billing overhead.

### Option 11: On-prem options (LBNL, PNNL, American Science Cloud)

Hosting agent sandboxes on national lab on-premises infrastructure (LBNL or PNNL) or the American Science Cloud.

* Good, because it could leverage existing institutional compute resources and keep data within DOE/lab environments.
* Bad, because it does not fit our existing production stack (GCP, Kubernetes, and Claude via GCP Vertex AI), adding cross-environment networking, latency, and integration complexity.
* Bad, because on-prem environments typically have higher operational friction for elastic, on-demand web workloads (<100 bursty user sessions) and local-to-prod parity.
* Bad, because American Science Cloud's capabilities, availability, and fit for user-facing agent sandboxing are currently unclear/immature for our timeline.

## More Information

* **Status:** {Update with current status of the E2B Embed GCP VM PoC — previously had a local Kubernetes PoC covering session lifecycle, network lockdown, and credential checks for a single user/session.}
* **Team agreement:** {names / date}
* **Related decisions:** {links}