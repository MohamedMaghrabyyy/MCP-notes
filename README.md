My notes for Anthropic's MCP servers course on deeplearning.ai

# Model Context Protocol (MCP)

## Overview

- An open-source standard that allows AI applications to connect to external systems and data sources.
- Comparable to REST APIs, which standardize how web applications communicate with backends.
- Anyone can wrap their own service in an MCP server and make it available to compatible AI applications.
- Instead of repeatedly implementing integrations and tools for different applications, we can expose services through MCP servers and reuse them across different AI applications.
- MCP can expose three main primitives:
  - **Tools:** Functions that the model can invoke.
  - **Resources:** Data sources that applications can retrieve and provide to the model.
  - **Prompts:** Reusable prompt templates that users can select.

## Architecture

MCP consists of three main components:

- **Host:** The AI application that needs to connect to external systems and data sources.
- **MCP Client:** Runs inside the host and maintains a 1:1 connection with an MCP server.
- **MCP Server:** Exposes tools, resources and prompts through the MCP protocol. It can run locally or remotely.

## Implementation

- MCP can be implemented using designated SDKs, such as the [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk).
- SDKs provide abstractions and decorators for defining tools, resources and prompts:
  - `@mcp.tool()`
  - `@mcp.resource()`
  - `@mcp.prompt()`

## Communication Lifecycle

The MCP communication lifecycle consists of three main phases:

1. **Initialization:** The client and server establish communication, negotiate the protocol version and exchange their supported capabilities.
2. **Message Exchange:** The client and server exchange requests, responses and notifications.
3. **Termination:** The connection is closed.

## MCP Transports

A **transport** defines how an MCP client and MCP server communicate, including how messages are transmitted, how connections are maintained, and whether the server can independently send messages to the client.

There are three transports worth knowing about, although only two are current standard transports. HTTP + SSE is the legacy transport.

### 1. stdio (Standard Input/Output)

**Local communication**

- The MCP client launches the MCP server as a local subprocess.
- They communicate through standard input (`stdin`) and standard output (`stdout`).
- The client sends messages through the server's stdin, and the server returns messages through stdout.
- No HTTP server or network connection is required.

**Typical use case:** Running a local MCP server alongside an AI application on the same machine.

Example: Claude Desktop launches a Python MCP server that provides access to local files.

### 2. HTTP + SSE (Server-Sent Events) — Legacy

**Remote communication**

This was the original standard transport for remote MCP servers.

- Uses HTTP POST requests to send messages from the client to the server.
- Uses a persistent Server-Sent Events (SSE) connection for the server to send messages back to the client.
- Supports server-initiated communication and stateful sessions.
- Relies on maintaining an open SSE connection.

**Limitation:** Maintaining persistent connections can complicate deployment and scaling, particularly in environments designed around stateless requests.

This transport was superseded by Streamable HTTP in the newer MCP specification.

### 3. Streamable HTTP

**Current standard for remote communication**

Introduced in the March 2025 MCP specification, it replaces the old HTTP + SSE transport.

- Uses HTTP POST requests for client-to-server communication.
- The server can return a normal HTTP response or an SSE stream.
- An optional HTTP GET request can establish an SSE stream for server-to-client messages.
- Supports both stateful and stateless server implementations.
- Does not require every client-server interaction to maintain a persistent connection.

**Typical use case:** Deploying remote MCP servers that multiple AI applications can connect to, with flexibility in deployment and scaling.

### Transport Comparison

| Feature | stdio | HTTP + SSE (Legacy) | Streamable HTTP |
|---|---|---|---|
| Communication | stdin/stdout | HTTP POST + SSE | HTTP POST + optional SSE |
| Local / Remote | Local | Remote | Remote |
| Stateful | Process-scoped | Yes | Optional |
| Stateless | No | No | Yes |
| Status | Current | Deprecated | Current |
| Main use | Local integrations | Legacy remote servers | Remote deployments |

## Important Notes

1. **MCP is not a replacement for REST APIs.** Your backend can still expose REST endpoints. You can build an MCP server that wraps those endpoints and exposes them in a standardized way to AI applications.

2. **The MCP server doesn't communicate directly with the LLM.** The host manages model interactions, while the MCP client handles communication with the server.

3. **Tools, Resources and Prompts have different purposes:**
   - Tools: Functions the model can invoke.
   - Resources: Data the application can retrieve and provide to the model.
   - Prompts: Reusable prompt templates that users can select.

4. **Transport is independent of MCP primitives.** You can expose the same tools, resources and prompts over stdio or Streamable HTTP without changing their fundamental definitions.

**Recommendation:** Focus on stdio for local integrations and Streamable HTTP for remote deployments. Keep HTTP + SSE in mind when working with legacy MCP implementations.

## Deploying an MCP Server Using Render

[Render](https://render.com/) is a cloud hosting platform that allows you to deploy an MCP server directly from a GitHub repository without manually managing the underlying server infrastructure.

### Deployment Process

1. Push your MCP server project to a GitHub repository.
2. Create a new **Web Service** on Render and connect your GitHub repository.
3. Configure the deployment:
   - **Runtime:** Python (or the language used by your server).
   - **Build Command:** Installs the project's dependencies, e.g. `pip install -r requirements.txt`.
   - **Start Command:** Runs the MCP server, e.g. `python research_server.py`.
4. Configure any required environment variables and secrets.
5. Deploy the service.

Render automatically:
- Clones the repository and builds the application.
- Installs dependencies using the build command.
- Runs the application using the start command.
- Assigns the deployed service a public URL ending in `.onrender.com`.
- Can automatically rebuild and redeploy the service whenever new commits are pushed to the connected branch.

### Important Considerations for MCP

- **Transport:** A remotely deployed MCP server should use Streamable HTTP rather than stdio, which is primarily intended for local subprocess communication.
- **Endpoint:** FastMCP servers commonly expose the MCP endpoint at `/mcp`, so the full URL would look like `https://your-service.onrender.com/mcp`.
- **Port:** Render provides a `PORT` environment variable. Your server must listen on the appropriate port and bind to `0.0.0.0` so it can receive external requests.
- **Authentication:** If the server exposes private data or functionality, implement authentication to prevent unauthorized access.
- **Free-tier limitations:** Free web services can spin down after 15 minutes of inactivity, resulting in cold starts when the next request arrives.

**Key idea:** Render handles the infrastructure and deployment process. You provide the source code, dependencies, build command, and start command, while ensuring your MCP server is configured for remote communication.



### Creating the MCP Server

- Initialize a `FastMCP` server instance named `mcp`.
- Define server tools using the `@mcp.tool()` decorator.
- `FastMCP` automatically generates the MCP schemas from function type hints and docstrings.

## Tool Discovery and Execution Flow

MCP clients can discover the tools exposed by an MCP server and invoke them through standardized protocol requests.

### Tool Discovery

1. The MCP client sends a `tools/list` request to the server.
2. The server returns the available tools, including their names, descriptions, and input schemas.
3. The host makes these tool definitions available to the LLM so it can decide which tools to use.

### Tool Execution

1. The LLM decides to invoke a tool based on the user's request and the available tool descriptions.
2. The host receives the LLM's tool-call request.
3. The MCP client sends a `tools/call` request to the appropriate MCP server, including the tool name and arguments.
4. The server validates the arguments and executes the corresponding function.
5. The server returns the result to the MCP client.
6. The host makes the result available to the LLM, which can use it to formulate its response or decide on another tool call.

**Important:** The LLM doesn't directly communicate with the MCP server or send MCP protocol requests. The host orchestrates model interactions, while the MCP client handles protocol communication.

## Resources vs. Tools vs. Prompts

Although all three are MCP primitives, they serve different purposes and have different interaction patterns.

| Primitive | Purpose | Control |
|---|---|---|
| Tools | Execute functions and perform actions. | Model-controlled |
| Resources | Expose data that can be retrieved and provided to the model. | Application-controlled |
| Prompts | Provide reusable prompt templates. | User-controlled |

### Tools
- Allow the LLM to perform actions, such as querying databases, calling APIs, or performing calculations.
- The LLM decides when to invoke them based on the available tool descriptions.

### Resources
- Expose data through URIs that clients can retrieve.
- Examples include documents, database records, configuration files, and application data.
- Unlike tools, resources are generally read-oriented and don't represent actions to be executed.
- The host/application decides how and when to retrieve resources and whether to provide their contents to the LLM.
- Resources can also support subscriptions and update notifications.

### Prompts
- Expose reusable prompt templates that can accept arguments.
- They allow users to select predefined workflows or interaction patterns.
- The client retrieves a prompt using `prompts/get`.

## Capabilities Negotiation

During initialization in the protocol version used by the course, the client and server exchange their supported capabilities.

- **Client capabilities:** Describe the functionality supported by the client.
- **Server capabilities:** Describe the functionality supported by the server.

For example, a server might advertise support for:
- Tools
- Resources
- Prompts

The client uses these capabilities to understand which protocol features are available and which operations it can perform.

FastMCP and other SDKs handle much of this capability declaration automatically based on the server's registered functionality.

## Notifications

MCP supports notifications, which are messages that do not require a response.

Unlike requests, notifications don't have request IDs and don't expect a corresponding response.

They are useful for communicating events and updates without requiring a complete request-response exchange.

Examples include:
- **Resource updates:** Notifying clients that a subscribed resource has changed.
- **List changes:** Notifying clients that the available tools, resources, or prompts have changed.
- **Progress updates:** Informing clients about the progress of long-running operations.

Notifications allow clients and servers to communicate changes and events without repeatedly polling for updates.

## Error Handling

MCP distinguishes between protocol-level errors and errors that occur during tool execution.

### 1. Protocol Errors
- Occur when an MCP request cannot be processed correctly at the protocol level.
- Examples include invalid requests, unknown methods, and invalid parameters.
- Represented using JSON-RPC error responses.

### 2. Tool Execution Errors
- Occur when a tool is successfully invoked but encounters a problem while executing.
- Examples include invalid business inputs, unavailable external services, and failed database operations.
- Returned as a tool result with `isError: true`.

**Important distinction:** A tool execution error can be returned as a normal MCP tool result, allowing the LLM to understand the failure and potentially retry with different arguments.

## Security Considerations

MCP servers can expose sensitive data and powerful operations, so security must be considered when implementing and deploying them.

Important considerations include:

- **Authentication:** Verify the identity of clients connecting to remote MCP servers. OAuth-based authorization is supported by the MCP authorization specification.
- **Authorization:** Ensure clients and users can only access the resources and execute the tools they are permitted to use.
- **Input validation:** Validate tool arguments instead of blindly trusting inputs generated by the LLM.
- **Secrets management:** Store API keys and credentials securely using environment variables or dedicated secrets-management services.
- **User consent:** Require appropriate user approval before performing sensitive or irreversible actions.
- **Least privilege:** Give MCP servers and their tools only the permissions they actually need.

**Important:** An MCP server should never blindly trust an LLM-generated tool call. Tool arguments and requested operations must be validated and authorized.

---

## Additional Clarifications

### 1. Transport and Stateful Connections

Statefulness is not exclusively determined by the transport.

- **stdio:** The server runs as a subprocess and can maintain application state throughout its lifetime. It is not inherently stateless.
- **HTTP + SSE:** The original transport supported stateful sessions using persistent SSE connections.
- **Streamable HTTP:** Supports both stateful and stateless server implementations.

A stateless server does not maintain client-specific session state between requests, whereas a stateful server can maintain such information.

### 2. Resources Are Application-Controlled

Resources are not necessarily retrieved and provided to the LLM automatically.

The host/application decides when to retrieve resources and how to incorporate their contents into the model's context.

### 3. Render Deployment

Running:

`python research_server.py`

is not sufficient by itself to deploy a remotely accessible MCP server.

The script must explicitly start an HTTP server using a remote-compatible transport such as Streamable HTTP, listen on Render's assigned port, and bind to `0.0.0.0`.

### 4. MCP Specification Versions

The initialization lifecycle described in these notes follows the protocol version taught in the course.

MCP evolves over time, so some details are version-dependent. In particular, the newer July 2026 specification removes the traditional initialization handshake and protocol-level session mechanism. When implementing MCP, check the specification version supported by your SDK and client.

---

## Useful References

- [Official MCP Specification](https://modelcontextprotocol.io/specification)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP Tools](https://modelcontextprotocol.io/docs/learn/server-concepts)
- [MCP Authorization](https://modelcontextprotocol.io/specification/draft/basic/authorization)
- [Render Documentation](https://render.com/docs/web-services)
