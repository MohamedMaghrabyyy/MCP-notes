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
