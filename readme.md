# Event-Driven Apps on Azure

This four-day class teaches Azure developers and software architects to design and build event-driven distributed applications on .NET 10. You build one system from the first module to the last: Grey Logistics, a last-mile parcel delivery company where shipments are booked, vans report their position and scanners report every parcel. Aspire models it, Container Apps and AKS host it, Service Bus, Event Grid and Event Hubs connect it, Cosmos DB keeps its history, and Dapr, durable workflows and AI agents finish it.

![A Grey Logistics courier loads parcels into a delivery van at the depot while a dispatcher checks the route on a laptop](demos/_images/grey-logistics.jpg)

Companion Material for Class Delivery by [Alexander Kastil](https://www.linkedin.com/in/alexander-kastil-3bb26511a/) containing:

- [Teachings & Demos](./demos)
- [Labs](./labs)

## Duration

4 Days

## Audience

- Azure Developers building distributed and event-driven applications
- Software Architects designing microservices on Azure

## Prerequisites & Requirements

- C# and .NET experience
- Azure development at AI-200 level
- Docker Desktop
- Azure Subscription
- GitHub Account

## Modules and Schedule

<table>
<thead><tr><th align="left">Time</th><th align="left" width="100%">Session</th></tr></thead>
<tbody>
<tr><th colspan="2" align="left">Day 1</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;09:30</td><td valign="top">Welcome &amp; Setup Check</td></tr>
<tr><td valign="top">09:30&nbsp;to&nbsp;10:30</td><td valign="top"><b><a href="demos/01-distributed-design/readme.md">Module 1: Designing Event-Driven Distributed Systems</a></b><br><a href="demos/01-distributed-design/01-monolith-vs-microservices/readme.md">Modular Monolith vs. Microservices</a><br><a href="demos/01-distributed-design/02-sync-async/readme.md">Sync vs. Async: Commands &amp; Events</a><br><a href="demos/01-distributed-design/03-event-storming/readme.md">Event Storming: Find Service Boundaries</a><br><a href="demos/01-distributed-design/04-event-types/readme.md">Event Types: Domain, Integration, CloudEvents</a><br><a href="demos/01-distributed-design/05-reliability-patterns/readme.md">Reliability Patterns: Outbox, Saga, Idempotency</a><br><a href="demos/01-distributed-design/06-pick-the-broker/readme.md">Azure Messaging: Pick the Broker</a></td></tr>
<tr><td valign="top">10:30&nbsp;to&nbsp;11:15</td><td valign="top">Lab: <a href="labs/01-distributed-design/readme.md">Event-Storm the Parcel Delivery Flow</a></td></tr>
<tr><td valign="top">11:15&nbsp;to&nbsp;11:30</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">11:30&nbsp;to&nbsp;13:00</td><td valign="top"><b><a href="demos/02-aspire/readme.md">Module 2: Building Distributed Apps with Aspire</a></b><br><a href="demos/02-aspire/01-apphost/readme.md">Aspire AppHost: Model the System</a><br><a href="demos/02-aspire/02-service-defaults/readme.md">ServiceDefaults: Telemetry, Resilience, Discovery</a><br><a href="demos/02-aspire/03-integrations/readme.md">Aspire Integrations: Hosting &amp; Client</a><br><a href="demos/02-aspire/04-dashboard/readme.md">Aspire Dashboard: Traces Across Services</a><br><a href="demos/02-aspire/05-polyglot/readme.md">Polyglot AppHost: Angular &amp; Python</a><br><a href="demos/02-aspire/06-testing/readme.md">Aspire Testing: Distributed Integration Tests</a></td></tr>
<tr><td valign="top">13:00&nbsp;to&nbsp;14:00</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">14:00&nbsp;to&nbsp;14:55</td><td valign="top">Lab: <a href="labs/02-aspire/readme.md">Model Grey Logistics in an Aspire AppHost</a></td></tr>
<tr><td valign="top">14:55&nbsp;to&nbsp;15:10</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">15:10&nbsp;to&nbsp;16:25</td><td valign="top"><b><a href="demos/03-hosting/readme.md">Module 3: Hosting on Container Apps &amp; AKS</a></b><br><a href="demos/03-hosting/01-aspire-deploy/readme.md">Aspire Deploy: ACR &amp; Container Apps</a><br><a href="demos/03-hosting/02-key-vault-app-config/readme.md">Key Vault &amp; App Configuration</a><br><a href="demos/03-hosting/03-revisions/readme.md">Revisions: Traffic Splitting &amp; Draining</a><br><a href="demos/03-hosting/04-aks/readme.md">AKS: Aspire-Generated Kubernetes Manifests</a><br><a href="demos/03-hosting/05-app-insights/readme.md">Application Insights: Traces &amp; KQL</a></td></tr>
<tr><th colspan="2" align="left">Day 2</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;09:55</td><td valign="top">Lab: <a href="labs/03-hosting/readme.md">Ship Grey Logistics to Container Apps</a></td></tr>
<tr><td valign="top">09:55&nbsp;to&nbsp;11:25</td><td valign="top"><b><a href="demos/04-service-bus/readme.md">Module 4: Reliable Messaging with Service Bus</a></b><br><a href="demos/04-service-bus/01-subscriptions-filters/readme.md">Topic Subscriptions: SQL Filters</a><br><a href="demos/04-service-bus/02-functions-triggers/readme.md">Azure Functions: Service Bus Triggers</a><br><a href="demos/04-service-bus/03-competing-consumers/readme.md">Competing Consumers: KEDA Scale Rules</a><br><a href="demos/04-service-bus/04-sessions/readme.md">Sessions: Ordered Message Processing</a><br><a href="demos/04-service-bus/05-dead-letter/readme.md">Dead-Letter Queues: Poison Messages</a><br><a href="demos/04-service-bus/06-idempotent-consumers/readme.md">Idempotent Consumers: Duplicate Detection</a></td></tr>
<tr><td valign="top">11:25&nbsp;to&nbsp;11:40</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">11:40&nbsp;to&nbsp;12:35</td><td valign="top">Lab: <a href="labs/04-service-bus/readme.md">Process Parcel Scans Reliably with Service Bus</a></td></tr>
<tr><td valign="top">12:35&nbsp;to&nbsp;13:35</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">13:35&nbsp;to&nbsp;15:05</td><td valign="top"><b><a href="demos/05-event-grid-hubs/readme.md">Module 5: Events &amp; Streams with Event Grid &amp; Event Hubs</a></b><br><a href="demos/05-event-grid-hubs/01-custom-topics/readme.md">Event Grid: Custom Topics &amp; Subscriptions</a><br><a href="demos/05-event-grid-hubs/02-filters-retries/readme.md">Event Grid: Filters, Retries, Dead-Letter</a><br><a href="demos/05-event-grid-hubs/03-namespaces-pull/readme.md">Event Grid Namespaces: Pull Delivery</a><br><a href="demos/05-event-grid-hubs/04-partitions-checkpoints/readme.md">Event Hubs: Partitions &amp; Checkpoints</a><br><a href="demos/05-event-grid-hubs/05-kafka/readme.md">Event Hubs: Kafka-Compatible Streaming</a><br><a href="demos/05-event-grid-hubs/06-signalr/readme.md">SignalR Service: Push to Browsers</a></td></tr>
<tr><td valign="top">15:05&nbsp;to&nbsp;15:20</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">15:20&nbsp;to&nbsp;16:05</td><td valign="top">Lab: <a href="labs/05-event-grid-hubs/readme.md">Stream Van Positions to a Live Map</a></td></tr>
<tr><th colspan="2" align="left">Day 3</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;10:45</td><td valign="top"><b><a href="demos/06-event-sourcing-cqrs/readme.md">Module 6: Event Sourcing &amp; CQRS with Cosmos DB</a></b><br><a href="demos/06-event-sourcing-cqrs/01-outbox/readme.md">Transactional Outbox: Atomic Publishing</a><br><a href="demos/06-event-sourcing-cqrs/02-change-feed-processor/readme.md">Change Feed Processor: Projections</a><br><a href="demos/06-event-sourcing-cqrs/03-cqrs/readme.md">CQRS: Separate Writes from Reads</a><br><a href="demos/06-event-sourcing-cqrs/04-read-models/readme.md">Read Models: Indexing, RUs, Consistency</a><br><a href="demos/06-event-sourcing-cqrs/05-redis-cache/readme.md">Managed Redis: Change-Feed Cache Invalidation</a><br><a href="demos/06-event-sourcing-cqrs/06-event-store/readme.md">Event Store: Aggregates &amp; Snapshots</a><br><a href="demos/06-event-sourcing-cqrs/07-event-versioning/readme.md">Event Versioning: Evolve Schemas Safely</a></td></tr>
<tr><td valign="top">10:45&nbsp;to&nbsp;11:00</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">11:00&nbsp;to&nbsp;12:00</td><td valign="top">Lab: <a href="labs/06-event-sourcing-cqrs/readme.md">Event-Source Shipments with an Outbox</a></td></tr>
<tr><td valign="top">12:00&nbsp;to&nbsp;13:00</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">13:00&nbsp;to&nbsp;14:45</td><td valign="top"><b><a href="demos/07-dapr/readme.md">Module 7: Dapr Building Blocks for Portable Services</a></b><br><a href="demos/07-dapr/01-sidecar/readme.md">Dapr Sidecar: Run with Aspire</a><br><a href="demos/07-dapr/02-service-invocation/readme.md">Service Invocation: mTLS &amp; Retries</a><br><a href="demos/07-dapr/03-state-stores/readme.md">State Stores: ETags &amp; Concurrency</a><br><a href="demos/07-dapr/04-pub-sub/readme.md">Pub/Sub: Swap Brokers via Components</a><br><a href="demos/07-dapr/05-resiliency/readme.md">Resiliency Policies: Retries &amp; Breakers</a><br><a href="demos/07-dapr/06-actors/readme.md">Dapr Actors: Virtual Actor Model</a><br><a href="demos/07-dapr/07-managed-dapr/readme.md">Managed Dapr: Container Apps vs. AKS</a></td></tr>
<tr><td valign="top">14:45&nbsp;to&nbsp;15:00</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">15:00&nbsp;to&nbsp;16:05</td><td valign="top">Lab: <a href="labs/07-dapr/readme.md">Make the Services Portable with Dapr</a></td></tr>
<tr><th colspan="2" align="left">Day 4</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;10:45</td><td valign="top"><b><a href="demos/08-durable-execution/readme.md">Module 8: Durable Execution, Workflows &amp; Sagas</a></b><br><a href="demos/08-durable-execution/01-durable-execution/readme.md">Durable Execution: Replay &amp; Determinism</a><br><a href="demos/08-durable-execution/02-durable-task-scheduler/readme.md">Durable Task Scheduler: Managed Backend</a><br><a href="demos/08-durable-execution/03-durable-functions/readme.md">Durable Functions: Orchestrations &amp; Entities</a><br><a href="demos/08-durable-execution/04-timers-events/readme.md">Durable Timers: External Events &amp; Approvals</a><br><a href="demos/08-durable-execution/05-durable-task-sdk/readme.md">Durable Task SDK: KEDA-Scaled Workers</a><br><a href="demos/08-durable-execution/06-dapr-workflow/readme.md">Dapr Workflow: Portable Orchestrations</a><br><a href="demos/08-durable-execution/07-saga/readme.md">Saga Orchestration: Compensating Activities</a></td></tr>
<tr><td valign="top">10:45&nbsp;to&nbsp;11:00</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">11:00&nbsp;to&nbsp;12:10</td><td valign="top">Lab: <a href="labs/08-durable-execution/readme.md">Orchestrate the Booking Saga</a></td></tr>
<tr><td valign="top">12:10&nbsp;to&nbsp;13:10</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">13:10&nbsp;to&nbsp;14:40</td><td valign="top"><b><a href="demos/09-ai-agents/readme.md">Module 9: AI Agents in Event-Driven Systems</a></b><br><a href="demos/09-ai-agents/01-extensions-ai/readme.md">Microsoft.Extensions.AI: Foundry Model Client</a><br><a href="demos/09-ai-agents/02-agent-subscribers/readme.md">Agent Subscribers: React to Events</a><br><a href="demos/09-ai-agents/03-durable-llm-calls/readme.md">LLM Calls: Durable Activities</a><br><a href="demos/09-ai-agents/04-rate-limits/readme.md">Rate Limits: Priority Queues &amp; KEDA</a><br><a href="demos/09-ai-agents/05-vector-search/readme.md">Vector Search: Change Feed Embeddings</a><br><a href="demos/09-ai-agents/06-agent-choreography/readme.md">Agent Choreography: Events vs. A2A</a></td></tr>
<tr><td valign="top">14:40&nbsp;to&nbsp;14:55</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">14:55&nbsp;to&nbsp;15:50</td><td valign="top">Lab: <a href="labs/09-ai-agents/readme.md">Add an Exception Agent to the Event Flow</a></td></tr>
</tbody>
</table>

## Contributing

Feel free to contribute. When contribute implement your changes / additions on a feature branch in your fork and issue a pull request after completion. An introduction video into forks and pull requests can be found [here](https://www.youtube.com/watch?v=nT8KGYVurIU)

## License & Re-Use

Copyright (c) 2026 Alexander Kastil / integrations.at. All rights reserved. These materials are proprietary and are **not** open-source or Creative Commons. Use is governed by the [LICENSE](LICENSE) file; the summary below is for convenience only and does not modify it.

- Personal Use only: a natural person may use the materials for their own private self-study, free of charge.
- Any use by or for a business, public body, school, university, association, or non-profit organization is prohibited without a paid written license. This includes learning partners, training providers, consultancies, and employers.
- Delivering the materials as a training, workshop, or course by any trainer or learning partner is prohibited without a paid written license, **whether the delivery is paid or free of charge, and whether the deliverer is for-profit or non-profit**.
- Redistribution, publication, hosting, and distribution of derivative works are not permitted.
- Governed by Austrian law; exclusive place of jurisdiction is Vienna, Austria (see the LICENSE for the full terms).

Participation in this project is also governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

For a commercial, non-profit, or training license, contact the author via [LinkedIn](https://www.linkedin.com/in/alexander-kastil/) or [email](mailto:alexander.kastil@integrations.at).

<br>

<p align="center">
  <a href="https://integrations.at/de/#ki-schulung">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="_images/footer-class-builder-dark.webp">
      <img src="_images/footer-class-builder-light.webp" width="100%" alt="Class Builder by integrations.at, part of the automated learning creation systems">
    </picture>
  </a>
</p>

<p align="center"><a href="https://integrations.at/de/#ki-schulung"><img src="_images/footer-facts.webp" width="100%" alt="Produced with Class Builder, part of the integrations.at automated learning creation systems. Any subject, any level: the same systems produce learning content on any subject and at any level. From guide to full course: a written guide or narrated slides, up to an on-demand course with quizzes and a final exam. Regenerated, not outdated: when the process behind a course changes, the systems regenerate its material."></a></p>

<p align="center"><img src="_images/footer-label-learning.webp" width="50%" alt="Learning"><img src="_images/footer-label-solutions.webp" width="50%" alt="Solutions"><a href="https://integrations.at/team-enablement/"><img src="_images/footer-link-1.webp" width="50%" alt="Learning: Training &amp; Team Enablement"></a><a href="https://integrations.at/knowledge-catalogue/"><img src="_images/footer-link-5.webp" width="50%" alt="Solutions: What We Build"></a><a href="https://integrations.at/team-enablement/in-depth-classes/"><img src="_images/footer-link-2.webp" width="50%" alt="Learning: Instructor-Led In-Depth Classes"></a><a href="https://integrations.at/ai-at-work/"><img src="_images/footer-link-6.webp" width="50%" alt="Solutions: AI at Work"></a><a href="https://integrations.at/team-enablement/course-production/"><img src="_images/footer-link-3.webp" width="50%" alt="Learning: E-Learning for Any Subject"></a><a href="https://integrations.at/agentic-engineering/"><img src="_images/footer-link-7.webp" width="50%" alt="Solutions: Agentic Engineering"></a><a href="https://integrations.at/team-enablement/agentic-educational-solutions/"><img src="_images/footer-link-4.webp" width="50%" alt="Learning: AI Tutors for Courses and Labs"></a><a href="https://integrations.at/enterprise-ai/"><img src="_images/footer-link-8.webp" width="50%" alt="Solutions: Enterprise AI"></a></p>

<p align="center">
  <br>
  <b>Your onboarding programme, product launch or compliance briefing as a class or course.</b>
  <br><br>
  <a href="https://integrations.at/about/#contact"><img src="_images/footer-send-request.webp" width="260" height="56" alt="Send a request"></a>
</p>
