# Flowvenue for Cursor

**Build once. Run from any AI.**

Flowvenue is a Conversational Process Platform that lets organizations build governed business processes once and make them available through conversational AI interfaces using the Model Context Protocol (MCP).

The official Flowvenue plugin for Cursor connects Cursor to the Flowvenue remote MCP server, allowing users to work with the business processes, data and operations their Flowvenue organization authorizes.

## What you can do

Depending on your Flowvenue organization, permissions and configured processes, you can use natural language in Cursor to:

- Discover available business processes and their capabilities
- Query business records and operational data
- Create and update records through governed workflows
- Run CRM, support, HR, approval and other operational processes
- Execute business actions exposed by Flowvenue through MCP

Flowvenue remains authoritative for authentication, authorization, organization isolation, permissions, process lifecycle, validation and business rules.

## Example prompts

```text
Show me the lead management processes available to me.
```

```text
Find the open leads assigned to me.
```

```text
Create a new lead for ACME and prepare it for qualification.
```

```text
Show me the support tickets that are still open.
```

```text
Which business processes can I use?
```

The exact tools and processes available depend on your Flowvenue organization and permissions.

## Architecture

```text
Cursor
  ↓
Flowvenue Cursor Plugin
  ↓
Model Context Protocol (MCP)
  ↓
Flowvenue
  ↓
Governed business processes
```

This repository contains only the Cursor integration. It does not contain the Flowvenue backend, customer business logic or customer data.

## Requirements

To use the plugin you need:

- An active Flowvenue organization
- MCP access enabled for your organization
- A valid Flowvenue MCP connection and authentication

## Authentication

Flowvenue MCP uses organization-scoped authentication. Credentials are never stored in this public repository.

When connecting Cursor to Flowvenue, use the authentication flow presented by the MCP client/server integration. Flowvenue validates the connection server-side and applies the organization context, runtime capabilities and tool permissions associated with that connection.

Never commit Flowvenue access tokens or other credentials to a project repository.

## Security

Flowvenue enforces operational security on the server side, including:

- Organization isolation
- Scoped permissions and runtime capabilities
- Controlled tool visibility and authorization
- Process validation and business rules
- Operational guardrails

Installing this plugin does not grant unrestricted access to Flowvenue. Users can only access capabilities authorized for their authenticated Flowvenue connection.

## About Flowvenue

Flowvenue turns enterprise operations into governed, AI-callable capabilities. Instead of rebuilding the same workflow for every AI interface, organizations can model a process once in Flowvenue and expose it through MCP-compatible clients.

Learn more at https://www.flowvenue.com.

## License

The code and configuration in this Cursor integration repository are released under the MIT License. Flowvenue itself is a proprietary SaaS platform and is subject to separate commercial terms.
