# Chapter 3: MCP Server Interaction - Connecting to Tools

In [Chapter 1: Agent](01_agent.md), we created Agents, our specialized virtual employees. In [Chapter 2: AugmentedLLM](02_augmentedllm.md), we gave them a "brain" (`AugmentedLLM`) to think and decide which tools to use. We saw our `finder_agent` could *theoretically* use tools like `fetch_url` or `read_file`.

But wait, where do these tools *actually* come from? They aren't built into the Agent itself or the LLM. They often live in separate, specialized programs. How does our Agent connect to these external programs and use their tools?

This chapter explains how Agents talk to external tools using the **Model Context Protocol (MCP)**.

## Motivation: Giving Agents Real-World Access

Imagine our `finder_agent`. Its job is to find information, which might involve:

1.  Fetching the content of a webpage (like `https://example.com`).
2.  Reading a file from your computer (like `/path/to/my_document.txt`).

These actions require interacting with the outside world – the internet or your file system. We need dedicated tools for this. In `mcp-agent`, these tools are often provided by separate programs called **MCP Servers**.

*   A `fetch` server might know how to access the internet.
*   A `filesystem` server might know how to read and write files.

The challenge is: how does our Python-based `finder_agent` securely and reliably communicate with these potentially external server programs? That's where **MCP Server Interaction** comes in. It's the system that manages the "phone lines" and the "language" agents use to talk to their tool providers.

## Key Concepts: The Communication Toolkit

Several components work together to make this communication happen:

1.  **MCP (Model Context Protocol):** Think of MCP as the **shared language** that Agents and external tool servers use to understand each other. It defines a standard way to list tools, call tools, pass arguments, and get results back. You don't need to know the deep details of the protocol itself, just that it enables communication.

2.  **MCP Server:** An **external program** that offers specific tools via the MCP language. Examples:
    *   `mcp-server-fetch`: A server providing tools like `fetch_url`.
    *   `mcp-server-filesystem`: A server providing tools like `read_file`, `write_file`, `list_directory`.
    *   *Analogy:* Think of MCP Servers as specialized tool shops (a web-access shop, a file-system shop).

3.  **`MCPServerSettings` (in `config.py`):** This is like the **address and instructions** for a specific MCP Server. It tells `mcp-agent` *how* to find and launch a server. For example, it might specify:
    *   `name`: The nickname we give this server (e.g., "fetch", "filesystem").
    *   `transport`: How to communicate (e.g., `stdio` - standard input/output, like talking to a command-line program; or `sse` - Server-Sent Events over HTTP).
    *   `command`: The actual command to run to start the server (e.g., `npx @mcp-ai/mcp-server-fetch`).
    *   `args`: Any arguments needed for the command.
    *   *Analogy:* The entry in your address book for the "web-access shop", including its location and how to knock on the door. We'll cover configuration files in detail in [Chapter 4: Settings & Configuration](04_settings___configuration.md).

4.  **`MCPServerRegistry`:** This component acts like a **directory or phonebook** that holds all the `MCPServerSettings` for the different servers your application might use. When an Agent needs to talk to "fetch", the registry provides the instructions on how to do it.

5.  **`MCPConnectionManager`:** This is the **operator** that manages the actual communication lines (connections). It uses the `MCPServerRegistry` to get the server details and handles:
    *   Starting the server process if needed.
    *   Establishing the connection (e.g., connecting via stdio).
    *   Managing the connection's lifecycle (connecting, disconnecting).
    *   Handling *persistent connections* (keeping the line open for multiple calls) vs. *non-persistent* connections (opening/closing the line for each call).
    *   *Analogy:* The telephone exchange operator who actually places the call and keeps the line connected if requested.

6.  **`MCPAggregator`:** This is the Agent's **internal toolbox manager**. An Agent actually *is* an `MCPAggregator` (it inherits from it!). When an Agent is configured with `server_names=["fetch", "filesystem"]`, its `MCPAggregator` part does the following:
    *   Uses the `MCPConnectionManager` to connect to *all* specified servers.
    *   Asks each connected server what tools it offers (using the MCP `list_tools` command).
    *   Presents a **single, unified list** of all tools from all connected servers to the Agent and its `AugmentedLLM`.
    *   When the `AugmentedLLM` decides to call a tool (e.g., `fetch_url`), the `MCPAggregator` figures out *which* server (`fetch`) provides that tool and routes the request to the correct connection managed by the `MCPConnectionManager`.
    *   It handles potential name conflicts by *namespacing* tools (e.g., if both `server_a` and `server_b` offer a tool named `do_thing`, the aggregator might present them as `server_a-do_thing` and `server_b-do_thing`).
    *   *Analogy:* The Agent's personal assistant who knows all the tool shops, keeps a combined catalog of all available tools, and knows exactly which shop to call for which tool.

## How It Works: Connecting the `finder_agent`

Let's trace the steps when our `finder_agent` (configured with `server_names=["fetch", "filesystem"]`) needs to use the `fetch_url` tool, triggered by the `AugmentedLLM`:

1.  **LLM Request:** The `AugmentedLLM` determines it needs to call `fetch_url` with specific arguments (e.g., `url="https://example.com"`).
2.  **Agent/Aggregator:** The `AugmentedLLM` tells the `finder_agent` to execute this tool call. Since `Agent` *is* an `MCPAggregator`, the `MCPAggregator` part handles it.
3.  **Tool Lookup:** The `MCPAggregator` looks at its combined tool list and identifies that the `fetch_url` tool belongs to the server named "fetch".
4.  **Get Connection:** The `MCPAggregator` asks the `MCPConnectionManager`: "I need to talk to the 'fetch' server."
5.  **Connection Manager:** The `MCPConnectionManager` checks:
    *   Is there already an active, persistent connection to "fetch"? If yes, use it.
    *   If not (or if using non-persistent connections):
        *   It asks the `MCPServerRegistry` for the settings for "fetch".
        *   The registry returns the `MCPServerSettings` (e.g., use `stdio`, run command `npx @mcp-ai/mcp-server-fetch`).
        *   The `MCPConnectionManager` starts the `npx @mcp-ai/mcp-server-fetch` process and establishes a `stdio` connection.
6.  **MCP Call:** The `MCPAggregator` now has a connection. It sends an MCP `call_tool` message over the connection: `{ "method": "mcp/callTool", "params": { "name": "fetch_url", "arguments": {"url": "https://example.com"} } }`.
7.  **Server Executes:** The external `mcp-server-fetch` program receives the MCP message, runs its internal logic to fetch the webpage content.
8.  **MCP Response:** The server sends an MCP result message back over the connection: `{ "result": { "content": [{ "type": "text", "text": "<html>...</html>" }] } }`.
9.  **Result Propagation:** The `MCPConnectionManager` receives the response, passes it to the `MCPAggregator`, which passes it back to the `AugmentedLLM`.
10. **LLM Continues:** The `AugmentedLLM` now has the webpage content and can continue processing the user's original request.

**Persistent vs. Non-Persistent:**

*   The `connection_persistence` flag (set when creating an `Agent` or `MCPAggregator`, defaults to `True`) controls whether the `MCPConnectionManager` keeps connections open (`True`) or opens/closes them for each call (`False`).
*   **Persistent (`True`):** Faster for frequent calls to the same server, but uses more resources (keeps server processes running).
*   **Non-Persistent (`False`):** Slower (needs to connect/disconnect each time), but uses fewer resources when idle.

## Examples: Seeing it in Action

### 1. Server Configuration (`MCPServerSettings`)

These settings are usually defined in a configuration file (like `mcp-agent.config.yaml`). We'll cover files in [Chapter 4: Settings & Configuration](04_settings___configuration.md), but here's a conceptual snippet:

```yaml
# --- Example mcp-agent.config.yaml snippet ---
mcp:
  servers:
    # Settings for the 'fetch' server
    fetch:
      description: "Server for fetching web content"
      transport: stdio  # Communicate via standard input/output
      command: npx      # The command to run
      args:            # Arguments for the command
        - --yes # Auto-confirm npx install prompts
        - "@mcp-ai/mcp-server-fetch@latest"
        - stdio
      read_timeout_seconds: 60 # How long to wait for a response

    # Settings for the 'filesystem' server
    filesystem:
      description: "Server for accessing local files"
      transport: stdio
      command: npx
      args:
        - --yes
        - "@mcp-ai/mcp-server-filesystem@latest"
        - stdio
      # We can specify which local directories this server can access
      roots:
        - uri: "file:///path/to/allowed/directory" # IMPORTANT: Must start with file://
          name: "my_files"
# --- End Example Snippet ---
```

**Explanation:**

*   This defines two servers: `fetch` and `filesystem`.
*   It tells `mcp-agent` how to run them (`npx ...`) and communicate (`stdio`).
*   The `filesystem` server is configured with a `root`, limiting its access to a specific directory for security.

### 2. Agent Using Servers

We saw this in Chapter 1. The `server_names` list connects the Agent to the configurations defined above.

```python
# --- From: examples/mcp_basic_agent/main.py (Simplified) ---
# Assume MCPApp is setup, loading the config from the YAML file
app = MCPApp(name="mcp_basic_agent")

async def main():
    async with app.run() as agent_app:
        # This Agent uses the 'fetch' and 'filesystem' servers
        # defined in the configuration.
        finder_agent = Agent(
            name="finder",
            instruction="You can find info online and in local files.",
            server_names=["fetch", "filesystem"], # Connects to servers in config
            # connection_persistence=True # Default is True
        )

        async with finder_agent:
            # Tools will come from BOTH fetch and filesystem servers
            tools = await finder_agent.list_tools()
            print("Finder Agent Tools:", [tool.name for tool in tools.tools])
            # Example: ['fetch-fetch_url', 'filesystem-read_file', ...]
            # Note: Tools might be namespaced by default depending on server implementation
```

**Explanation:**

*   The `Agent` is created with `server_names=["fetch", "filesystem"]`.
*   Internally, its `MCPAggregator` will use the `MCPConnectionManager` and `MCPServerRegistry` (which loaded the YAML) to connect to these two servers.
*   `list_tools()` shows a combined list from both servers, possibly namespaced like `fetch-fetch_url`.

### 3. Using the `MCPAggregator` Directly (Advanced)

While Agents use `MCPAggregator` internally, you can also use it directly if you just need to interact with server tools without the full Agent/LLM setup.

```python
# --- From: examples/mcp_server_aggregator/main.py (Simplified) ---
import asyncio
from mcp_agent.app import MCPApp
from mcp_agent.mcp.mcp_aggregator import MCPAggregator

app = MCPApp(name="mcp_server_aggregator")

async def example_usage():
    await app.initialize() # Ensure config is loaded

    # Create an aggregator connecting to two servers
    # Using non-persistent connections here for demonstration
    aggregator = await MCPAggregator.create(
        server_names=["fetch", "filesystem"],
        connection_persistence=False, # Connect/disconnect each time
    )

    try:
        # List all tools from both servers
        tools_result = await aggregator.list_tools()
        print("Aggregated Tools:", [t.name for t in tools_result.tools])

        # Call a tool - aggregator finds the right server ('filesystem')
        readme_content = await aggregator.call_tool(
            name="filesystem-read_file", # Use namespaced name
            arguments={"path": "README.md"}
        )
        print("Read README:", str(readme_content.content[0].text)[:100] + "...")

        # Call another tool - aggregator finds 'fetch' server
        todo_content = await aggregator.call_tool(
            name="fetch-fetch", # Server provides 'fetch' tool, namespaced: 'fetch-fetch'
            arguments={"url": "https://jsonplaceholder.typicode.com/todos/1"}
        )
        print("Fetched TODO:", todo_content.content[0].text)

    finally:
        # Important: Close connections when done
        await aggregator.close()

if __name__ == "__main__":
    asyncio.run(example_usage())
```

**Explanation:**

*   We create an `MCPAggregator` directly, telling it to manage `fetch` and `filesystem`.
*   We set `connection_persistence=False`, so it connects and disconnects for each `call_tool`.
*   We call tools using their *namespaced* names (e.g., `filesystem-read_file`). The aggregator routes the call to the correct server.
*   The `aggregator.close()` ensures connections are properly shut down, especially important for persistent connections.

## Under the Hood: The Communication Flow

Let's visualize the process when an Agent (which *is* an Aggregator) calls a tool like `filesystem-read_file`.

```mermaid
sequenceDiagram
    participant User
    participant MyAgent as Agent / MCPAggregator
    participant ConnMgr as MCPConnectionManager
    participant Registry as MCPServerRegistry
    participant FileServer as MCP Server ('filesystem')

    User->>MyAgent: agent.call_tool('filesystem-read_file', args)
    MyAgent->>MyAgent: Identify server: 'filesystem', tool: 'read_file'
    MyAgent->>ConnMgr: Get connection for 'filesystem'
    ConnMgr->>ConnMgr: Check for existing persistent connection
    alt No active connection OR non-persistent mode
        ConnMgr->>Registry: Get settings for 'filesystem'
        Registry-->>ConnMgr: Return MCPServerSettings (command, transport, etc.)
        ConnMgr->>FileServer: Start process & establish connection (e.g., stdio)
        FileServer-->>ConnMgr: Connection established
    end
    ConnMgr-->>MyAgent: Provide connection handle
    MyAgent->>FileServer: Send MCP 'call_tool' (read_file) message via connection
    FileServer->>FileServer: Execute read_file logic
    FileServer-->>MyAgent: Send MCP result message (file content) via connection
    MyAgent-->>User: Return CallToolResult
    opt Non-persistent mode
       MyAgent->>ConnMgr: Signal call complete
       ConnMgr->>FileServer: Close connection & terminate process
    end
```

**Code Glance:**

*   **Agent Inheritance:** The `Agent` class inherits directly from `MCPAggregator`, giving it the tool management capabilities.
    ```python
    # --- From: src/mcp_agent/agents/agent.py (Simplified) ---
    class Agent(MCPAggregator): # Agent IS an MCPAggregator
        def __init__(
            self,
            name: str,
            instruction: str = "...",
            server_names: List[str] = None, # Passed to MCPAggregator
            functions: List[Callable] = None,
            connection_persistence: bool = True, # Passed to MCPAggregator
            # ... other params ...
        ):
            # Call MCPAggregator's init to set up server handling
            super().__init__(
                server_names=server_names or [],
                connection_persistence=connection_persistence,
                name=name, # Pass agent name for logging
                # ... other params ...
            )
            self.name = name
            self.instruction = instruction
            # ... agent specific setup ...

        async def call_tool(self, name: str, arguments: dict | None = None) -> CallToolResult:
            # If it's not a local function or special tool...
            if name not in self._local_tools:
                # ...delegate the call to the MCPAggregator part to handle servers
                return await super().call_tool(name, arguments)
            else:
                # ...handle local function call...
                pass
    ```

*   **Aggregator Routing:** The `MCPAggregator.call_tool` method figures out the server and uses the connection manager.
    ```python
    # --- From: src/mcp_agent/mcp/mcp_aggregator.py (Simplified) ---
    class MCPAggregator(ContextDependent):
        # ... (initialization stores server_names, persistence flag) ...

        async def call_tool(self, name: str, arguments: dict | None = None) -> CallToolResult:
            if not self.initialized: await self.load_servers()

            # 1. Find which server provides the tool (using namespacing)
            server_name, local_tool_name = self._parse_capability_name(name, "tool")
            if not server_name: raise ValueError(f"Tool '{name}' not found")

            logger.info(f"Routing tool '{local_tool_name}' to server '{server_name}'")

            # 2. Define the actual call logic
            async def try_call_tool(client: ClientSession):
                return await client.call_tool(name=local_tool_name, arguments=arguments)

            # 3. Get connection & execute
            if self.connection_persistence:
                # Get persistent connection via manager
                server_conn = await self._persistent_connection_manager.get_server(
                    server_name, # ...
                )
                return await try_call_tool(server_conn.session)
            else:
                # Create temporary connection via registry helper 'gen_client'
                async with gen_client(server_name, server_registry=self.context.server_registry) as client:
                    return await try_call_tool(client)
    ```

*   **Connection Manager Getting Server:** The `MCPConnectionManager.get_server` handles launching and returning connections.
    ```python
    # --- From: src/mcp_agent/mcp/mcp_connection_manager.py (Simplified) ---
    class MCPConnectionManager(ContextDependent):
        # ... (manages running_servers dict, task group _tg) ...

        async def get_server(self, server_name: str, ...) -> ServerConnection:
            async with self._lock: # Prevent race conditions
                server_conn = self.running_servers.get(server_name)
                if server_conn and server_conn.is_healthy():
                    return server_conn # Return existing healthy connection

            # Not running or unhealthy, need to launch it
            server_conn = await self.launch_server(server_name, ...)
            await server_conn.wait_for_initialized() # Wait until ready
            if not server_conn.is_healthy(): raise ServerInitializationError(...)
            return server_conn

        async def launch_server(self, server_name: str, ...) -> ServerConnection:
            # 1. Get config from registry
            config = self.server_registry.registry.get(server_name)
            if not config: raise ValueError(...)

            # 2. Define how to create the transport (stdio/sse) based on config
            def transport_context_factory():
                if config.transport == "stdio":
                    # Use helper that runs command and handles stdio/stderr
                    return stdio_client_with_rich_stderr(...)
                elif config.transport == "sse":
                    return sse_client(config.url)
                # ...

            # 3. Create ServerConnection object (holds session, state)
            server_conn = ServerConnection(server_name, config, transport_context_factory, ...)

            # 4. Start the background task to manage connection lifecycle
            async with self._lock:
                self.running_servers[server_name] = server_conn
                self._tg.start_soon(_server_lifecycle_task, server_conn) # Runs connect/init

            return server_conn
    ```

## Conclusion

You've learned how `mcp-agent` manages interactions with external tool providers (MCP Servers):

*   **MCP** is the common language.
*   **MCP Servers** are external programs offering tools (like file access or web fetching).
*   **`MCPServerSettings`** defines how to run and connect to a specific server.
*   **`MCPServerRegistry`** holds all these settings (the "phonebook").
*   **`MCPConnectionManager`** manages the actual connections (the "operator").
*   **`MCPAggregator`** (which `Agent` uses) unites tools from multiple servers and routes calls correctly (the "personal assistant").

This system allows Agents to safely and reliably access a potentially vast range of tools beyond their built-in capabilities, forming the basis of their interaction with the outside world.

Now that we understand *how* Agents connect to servers, let's look more closely at how we *configure* these connections, along with other application settings.

**Next:** [Chapter 4: Settings & Configuration](04_settings___configuration.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)