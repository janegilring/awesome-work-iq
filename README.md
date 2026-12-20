# Awesome Work IQ

> A curated list of Microsoft Work IQ resources, developer tools, MCP integrations, agent skills, samples, and community projects.

[Work IQ](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/) is the workplace intelligence layer behind Microsoft 365 Copilot. It gives agents permission-aware chat, context, tools, and workspaces built from Microsoft 365 and connected business data, through MCP, Agent-to-Agent (A2A), and REST APIs. This list collects public resources for developers who build with it.

**Scope:** Work IQ is the focus. Broader [Microsoft IQ](#microsoft-iq-context) resources, which also cover Fabric IQ and Foundry IQ, are included only where they add useful context.

**Conventions:** Unmarked entries are published by Microsoft. Entries marked *(community)* are maintained independently and are not Microsoft products. *(preview)* marks features that Microsoft documents as preview.

Using Work IQ requires a Microsoft 365 tenant where it has been enabled, including billing setup and administrator consent. See [Enable your tenant for Work IQ](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/enable-work-iq).

## Contents

- [Official documentation](#official-documentation)
- [Work IQ CLI and MCP](#work-iq-cli-and-mcp)
- [Getting started and tutorials](#getting-started-and-tutorials)
- [Developer tools](#developer-tools)
- [Agent skills and plugins](#agent-skills-and-plugins)
- [Sample applications](#sample-applications)
- [Evaluation, testing, and debugging](#evaluation-testing-and-debugging)
- [Security and governance](#security-and-governance)
- [Blogs, videos, and presentations](#blogs-videos-and-presentations)
- [Microsoft IQ context](#microsoft-iq-context)
- [Contributing](#contributing)

## Official documentation

### Start here

- [Work IQ overview](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/) - Architecture (chat, context, tools, and workspaces), supported protocols, and the usage-based pricing model.
- [Work IQ API overview](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/api-overview) - Compares the A2A, REST, and MCP interfaces, with request examples.
- [Enable your tenant for Work IQ](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/enable-work-iq) - Tenant setup, including billing prerequisites and provisioning the Work IQ service principal.

### Model Context Protocol (MCP)

- [Work IQ MCP overview](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/overview) - How agents get tool-based access to Microsoft 365 data, including tool categories, resource paths, and authentication.
- [MCP tool reference](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/tool-reference) - Parameters and examples for every tool the Work IQ MCP server exposes.
- [MCP entity model](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/entity-model) - Resource paths, generic tools, and runtime schema discovery for Microsoft 365 entities and Copilot connectors.
- [Use the retrieve tool](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/retrieve) - Search Microsoft 365 and connected enterprise data to return grounding content for agents.
- [Migrate from the Copilot Retrieval API](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/migrate-retrieval-api) - Move delegated, agentic retrieval workflows to the Work IQ MCP retrieve tool.

### A2A and REST

- [A2A overview](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/a2a/overview) - Use the Agent-to-Agent protocol so your agents can communicate and collaborate with Work IQ.
- [A2A quickstart](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/a2a/quickstart) - Test your tenant configuration over A2A.
- [Handle authentication and input requests in A2A](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/a2a/handle-task-interactions) - Resume paused A2A tasks that need sign-in, confirmation, or more input.
- [REST API overview](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/rest/overview) - Start and continue Microsoft 365 Copilot conversations programmatically.
- [Use Copilot connectors with Work IQ APIs](https://learn.microsoft.com/microsoft-365/copilot/connectors/connectors-in-work-iq-apis) - How content from Copilot connectors is exposed through MCP, A2A, and REST.

### Workload tools

- [SharePoint Tools](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/sharepoint-iq) *(preview)* - SharePoint scenarios, required permissions, and scope-filtered resource paths.
- [Office Document Tools](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/office-agent-iq) *(preview)* - Creating and editing Word, Excel, and PowerPoint artifacts.
- [Copilot Pages Tools](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/pages-iq) *(preview)* - Scenarios, permissions, and creation and editing workflows for Copilot Pages.
- [Engage Tools](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/engage-tools-for-work-iq) *(preview)* - Search Viva Engage conversations, communities, and people.
- [Work IQ Listen](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/listen) *(preview)* - Subscribe to workplace events and receive notifications.
- [Real-time transcripts](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/real-time-transcripts) *(preview)* - Stream the transcript of a live Teams meeting or call through the Work IQ MCP server.

### Business applications

- [Business Applications in Work IQ](https://learn.microsoft.com/power-apps/maker/data-platform/business-applications-work-iq) - Bring Dynamics 365 and Power Apps data to Copilot and agents alongside Microsoft 365 context.
- [Business Applications in Work IQ administration](https://learn.microsoft.com/power-platform/admin/business-applications-work-iq/) - Access control, governance, and cost management for admins.
- [Dynamics 365 ERP in Work IQ](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/copilot/erp-in-work-iq) *(preview)* - Bring finance and operations data, business logic, and business skills to Copilot and agents, and how to enable it.

### Work IQ in AI assistants and agent platforms

- [Microsoft Foundry](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/quickstart/foundry) - Create a Work IQ connection in a Foundry project and add its tools to a Foundry agent.
- [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/work-iq) *(preview)* - Connect Foundry agents to Work IQ, with examples for Python, C#, JavaScript, Java, and REST.
- [Microsoft Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/add-work-iq) *(preview)* - Connect Work IQ to an agent and choose which workloads it can use.
- [Claude](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/claude) - Register a Microsoft Entra app with delegated Work IQ permissions and connect Claude to the Work IQ MCP server.
- [ChatGPT](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/chatgpt-plugin) - Install Work IQ in ChatGPT, grant admin consent, and configure billing.
- [Gemini Enterprise](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/gemini-enterprise) - Configure authentication and billing, then connect each user's Microsoft 365 account.

## Work IQ CLI and MCP

- [microsoft/work-iq](https://github.com/microsoft/work-iq) - Official repository and GitHub Copilot CLI plugin marketplace for the hosted Work IQ MCP plugin and the separate npm-based CLI. Use its issues to report Work IQ bugs and feedback.
- [Work IQ CLI documentation](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/cli) - Install the `@microsoft/workiq` package, use `workiq ask` and `workiq mcp`, and configure the local MCP server in VS Code and other clients.
- [Connect GitHub Copilot CLI to the Work IQ MCP server](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/quickstart/github-copilot-cli) - Quickstart for the remote MCP server and its skills.

## Getting started and tutorials

- [Work IQ in the Microsoft IQ Series](https://github.com/microsoft/iq-series/tree/main/Work-IQ) - Video episodes with step-by-step cookbooks covering Work IQ architecture, A2A, and MCP tooling with GitHub Copilot CLI.
- [Copilot Developer Camp: Work IQ](https://microsoft.github.io/copilot-camp/pages/work-iq/) - Hands-on labs for setup and the CLI, A2A, MCP, and REST.
- [Interactive Demo for Copilot Extensibility Products](https://interactivedemo.microsoft.com/) - Browser-based explorer for the Work IQ MCP tools, A2A, and REST API. Inspect tool schemas and sample requests and responses in Demo mode, or sign in to make live calls.
- [Starter Pack for Work IQ](https://github.com/microsoft/Work-IQ-Starter-Pack) - PowerShell scripts that load fictitious users, Teams, SharePoint, email, and Dynamics 365 data into a demo or developer tenant, plus labs that use the data. Not for production tenants.

## Developer tools

- [Work IQ Dev Tools (WIQD)](https://github.com/microsoft/wiqd) - CLI and coding-assistant plugin for GitHub Copilot CLI and Claude Code that create, validate, provision, package, and publish Microsoft 365 Copilot plugins, and run evals against declarative-agent components. The CLI is distributed through npm; its source isn't public. See the [documentation](https://microsoft.github.io/wiqd/).
- [Microsoft 365 Agents Toolkit plugin](https://github.com/microsoft/work-iq/tree/main/plugins/microsoft-365-agents-toolkit) - GitHub Copilot CLI plugin for scaffolding, manifest development, capability configuration, and evaluation of declarative agents.

## Agent skills and plugins

- [Work IQ plugin catalog](https://github.com/microsoft/work-iq/blob/main/PLUGINS.md) - The plugins in the Work IQ marketplace and the skills each one provides.
- [workiq plugin](https://github.com/microsoft/work-iq/tree/main/plugins/workiq) - Connects GitHub Copilot CLI to the hosted Work IQ MCP endpoint, with skills for retrieval, Copilot delegation, and entity operations.
- [workiq-productivity plugin](https://github.com/microsoft/work-iq/tree/main/plugins/workiq-productivity) - Read-only skills for email, meetings, calendar, Teams, SharePoint, projects, and people, backed by the local Work IQ CLI.
- [aloth/PowerSkills](https://github.com/aloth/PowerSkills) *(community)* - Windows PowerShell skills for AI agents that return structured JSON, including a `workiq` skill that wraps the Work IQ CLI.
- [stefanstranger/obsidian-workiq-plugin](https://github.com/stefanstranger/obsidian-workiq-plugin) *(community)* - Obsidian desktop plugin that sends a question to the Work IQ CLI and inserts the answer into the active note.
- [Aanerud/claude-code-workiq-plugin](https://github.com/Aanerud/claude-code-workiq-plugin) *(community)* - Claude Code plugin with slash commands, an agent, a skill, and MCP configuration for Work IQ. Last updated before Work IQ's general availability in June 2026.

## Sample applications

- [microsoft/work-iq-samples](https://github.com/microsoft/work-iq-samples) - .NET, Rust, and Swift clients for the Work IQ API over A2A and REST, with scripts for the required Entra app registration.
- [tolgaki/margo](https://github.com/tolgaki/margo) *(community)* - Personal Microsoft 365 assistant built on GitHub Copilot CLI and the Work IQ MCP server that asks for approval before sending anything as the user. Includes a [guide to building on Work IQ](https://github.com/tolgaki/margo/blob/main/docs/work-iq/README.md).
- [danielmeppiel/meeting-2-code](https://github.com/danielmeppiel/meeting-2-code) *(community)* - Demo that extracts requirements from a Microsoft 365 meeting with Work IQ MCP, compares them with a repository through the GitHub Copilot SDK, and assigns the resulting issues to the Copilot coding agent. Last updated before general availability.
- [brittanyellich/command-center-lite](https://github.com/brittanyellich/command-center-lite) *(community)* - Electron and React personal dashboard that shows Microsoft 365 meetings from Work IQ alongside a daily briefing and local tasks. Last updated before general availability.

## Evaluation, testing, and debugging

- [likamrat/wire](https://github.com/likamrat/wire) *(community)* - Work IQ Request Explorer. Inspects Work IQ activity recorded by the GitHub Copilot app and CLI, showing the tools each request called, their results, and why calls failed. Data stays on your computer.
- [Margo evaluation scenarios](https://github.com/tolgaki/margo/blob/main/evals/README.md) *(community)* - Example of evaluating an assistant built on Work IQ with synthetic scenarios, fictional sources, imported traces, and human-reviewed rubric dimensions.

[Work IQ Dev Tools](#developer-tools) and the [Microsoft 365 Agents Toolkit plugin](#developer-tools) also include evaluation workflows for declarative agents.

## Security and governance

- [Work IQ API permissions reference](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/permissions) - The delegated permissions apps can request, including `WorkIQAgent.Ask`, `WorkIQ.Read`, and `WorkIQ.Act`.
- [Policy governance for Work IQ MCP](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/policy-governance-mcp) - How the Work IQ policy layer controls MCP tool access.
- [Tenant administrator enablement guide](https://github.com/microsoft/work-iq/blob/main/ADMIN-INSTRUCTIONS.md) - Granting admin consent for the Work IQ CLI and MCP server.
- [MCP server options in Agent 365](https://learn.microsoft.com/microsoft-agent-365/tooling-servers-overview) - Compares Work IQ MCP with Microsoft-hosted workload-specific and custom MCP servers available to agents.

## Blogs, videos, and presentations

### Blog posts

- [GitHub Copilot meets Microsoft IQ!](https://devblogs.microsoft.com/microsoft365dev/github-copilot-meets-microsoft-iq/) - Microsoft 365 Developer Blog, December 2026. Using the Work IQ plugin and remote MCP server in GitHub Copilot, with a demo that builds an app from requirements shared in Teams.
- [What's new in Work IQ at Ignite 2026: agents that get work done](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219) - Microsoft 365 Blog, November 2026. Listen, SharePoint tools, business applications, memory, `WorkIQ.Read` and `WorkIQ.Act` permissions, and agent policies.
- [Work IQ: SharePoint Tools](https://devblogs.microsoft.com/microsoft365dev/work-iq-sharepoint-mcp-tools/) - Microsoft 365 Developer Blog, November 2026. SharePoint tools for the Work IQ API.
- [Work IQ: the new retrieve tool](https://devblogs.microsoft.com/microsoft365dev/work-iq-retrieve-october-2026/) - Microsoft 365 Developer Blog, October 2026. How the retrieve tool grounds agents in work content.
- [Announcing the new Work IQ APIs](https://www.microsoft.com/en-us/copilot/blog/2026/06/02/announcing-the-new-work-iq-apis/) - Microsoft Copilot Blog, June 2026. Launch announcement for the Work IQ APIs.
- [Work IQ: Production-ready intelligence for every agent](https://devblogs.microsoft.com/microsoft365dev/work-iq-production-ready-intelligence-for-every-agent/) - Microsoft 365 Developer Blog, June 2026. The Work IQ API release, including MCP, governance, and billing.
- [Microsoft Ignite 2025: Copilot and agents built to power the Frontier Firm](https://www.microsoft.com/en-us/copilot/blog/2025/11/18/microsoft-ignite-2025-copilot-and-agents-built-to-power-the-frontier-firm/) - Microsoft Copilot Blog, November 2025. The announcement that introduced Work IQ.

### Microsoft Ignite 2026 sessions

Recordings are available on demand.

- [What's new in Work IQ (BRK304)](https://ignite.microsoft.com/en-US/sessions/BRK304) - New capabilities, retrieval and grounding, and integration patterns for agents.
- [Build personalized AI experiences with Work IQ (BRK302)](https://ignite.microsoft.com/en-US/sessions/BRK302) - Using Work IQ from declarative agents, Copilot Studio, GitHub Copilot, and third-party platforms.
- [Work IQ governance and trust: Control the intelligence layer (BRK296)](https://ignite.microsoft.com/en-US/sessions/BRK296) - Data access, policy controls, consumption monitoring, and cost management for administrators.
- [Give agents and people the business context to act with Work IQ (BRK299)](https://ignite.microsoft.com/en-US/sessions/BRK299) - Business Applications in Work IQ across CRM, ERP, and Microsoft 365.
- [Work IQ: Powering Copilot for the Frontier Firm (BRK210)](https://ignite.microsoft.com/en-US/sessions/BRK210) - Overview of Work IQ in Microsoft Copilot and customer examples.
- [Build AI-ready teams with Work IQ people and org context (THR853)](https://ignite.microsoft.com/en-US/sessions/THR853) - How people and organizational context in Work IQ personalizes Copilot.

### Event news and video series

- [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) - Official Ignite 2026 announcements. See the Microsoft IQ and Work IQ sections.
- [The Microsoft IQ Series](https://www.youtube.com/playlist?list=PLcCa-RnyxkMM) - Microsoft Developer video series, including the Work IQ episodes.

## Microsoft IQ context

- [Microsoft IQ documentation](https://learn.microsoft.com/microsoft-iq/) - The broader enterprise intelligence layer that Work IQ is part of.
- [Introducing the new Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/) - Microsoft Azure Blog, November 2026. Microsoft IQ's general availability, covering context management across Work IQ, Fabric IQ, Foundry IQ, and Web IQ, and business plugins.
- [Learn how to use the four IQs](https://techcommunity.microsoft.com/blog/AzureDevCommunityBlog/learn-how-to-use-the-four-iqs-web-iq-work-iq-fabric-iq-foundry-iq/4542916) - Recap of a livestream series on grounding agents with Web IQ, Work IQ, Fabric IQ, and Foundry IQ using Python.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then [suggest a resource](https://github.com/janegilring/awesome-work-iq/issues/new?template=suggest-resource.yml) or open a pull request.

## Disclaimer

This is an **unofficial, community-maintained** list. It is not an official Microsoft repository and does not imply endorsement by Microsoft. Microsoft, Microsoft 365, Copilot, and Work IQ are trademarks of their respective owners.
