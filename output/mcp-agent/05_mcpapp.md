# Chapter 5: MCPApp - The Application Control Center

In [Chapter 4: Settings & Configuration](04_settings___configuration.md), we learned how `mcp-agent` uses configuration files (`config.yaml` and `secrets.yaml`) to manage settings like API keys, server details, and logging preferences. We saw that these settings are loaded automatically.

But *what* exactly loads these settings? And how do we actually *start* our `mcp-agent` application, ensuring all necessary components like logging and connections to MCP servers are properly initialized before our agents start working?

This is where the **`MCPApp`** comes in. It's the main entry point and control center for your entire `mcp-agent` application.

## Motivation: Starting Your Engine

Imagine you've built your specialized agents like the `finder_agent` ([Chapter 1: Agent](01_agent.md)), equipped it with an LLM brain ([Chapter 2: AugmentedLLM](02_augmentedllm.md)), and configured its connections to the `fetch` and `filesystem` servers ([Chapter 3: MCP Server Interaction](03_mcp_server_interaction.md) & [Chapter 4: Settings & Configuration](04_settings___configuration.md)).

Now, you need a way to "turn on" the whole system. You need something that:

1.  Reads the configuration files.
2.  Sets up the logging system so you can see what's happening.
3.  Prepares the connection manager so agents *can* connect to servers when needed.
4.  Provides a clean way to start and eventually stop the application, ensuring all resources are released properly.

Trying to manage all this setup and teardown manually for every application would be tedious and error-prone. `MCPApp` handles this complexity for you.

## What is MCPApp?

Think of `MCPApp` as the **main power switch and control panel** for your `mcp-agent` system. It's a class you instantiate at the beginning of your application script. Its primary jobs are:

1.  **Loading Configuration:** It triggers the loading of `mcp_agent.config.yaml` and `mcp_agent.secrets.yaml` into a structured `Settings` object.
2.  **Initializing Shared Resources:** It sets up essential background services based on the configuration:
    *   **Logging:** Configures where log messages go (console, file) and how detailed they are.
    *   **Context:** Creates a central `Context` object holding shared resources like the loaded `Settings`, the `MCPServerRegistry` (server "phonebook"), the `MCPConnectionManager` (server connection "operator"), and the execution engine.
    *   **(Optional) Model Selector:** Initializes a helper for choosing the best LLM based on criteria like cost, speed, and intelligence.
3.  **Managing Lifecycle:** It provides a standard way to start (`run()`) and stop (`cleanup()`) the application, ensuring resources like server connections are managed correctly.

You typically interact with `MCPApp` using an `async with` block, which handles the setup and teardown automatically.

## How to Use MCPApp

Using `MCPApp` is straightforward and provides the foundation for running your agents.

### Basic Structure

Most `mcp-agent` applications follow this pattern:

```python
# --- From: examples/mcp_basic_agent/main.py (Simplified) ---
import asyncio
from mcp_agent.app import MCPApp
from mcp_agent.agents.agent import Agent
from mcp_agent.workflows.llm.augmented_llm_openai import OpenAIAugmentedLLM

# 1. Create an MCPApp instance
#    - Give it a name for logging/identification.
#    - It will automatically look for configuration files.
app = MCPApp(name="mcp_basic_agent")

async def main_logic():
    # 2. Use 'app.run()' as an asynchronous context manager
    #    - This handles initialization (loading config, setting up logging/servers)
    #      and cleanup (shutting down connections).
    async with app.run() as agent_app:
        # 'agent_app' is the MCPApp instance itself, now fully initialized.

        # 3. Access shared resources via 'agent_app'
        logger = agent_app.logger  # Get the configured logger
        context = agent_app.context # Get the context (settings, registry, etc.)

        logger.info("Application started!")
        logger.info("Loaded config sample:", data=context.config.openai)

        # --- Your Agent code goes here ---
        # Now you can create and use Agents, which rely on the
        # initialized context (especially for server connections).
        finder_agent = Agent(
            name="finder",
            instruction="You find information online or in files.",
            server_names=["fetch", "filesystem"], # Uses registry from context
        )

        async with finder_agent: # Agent context manager also uses app context
            llm = await finder_agent.attach_llm(OpenAIAugmentedLLM)
            result = await llm.generate_str(
                message="What is the first heading in the README.md file?"
            )
            logger.info(f"Agent Result: {result}")
        # --- End of Agent code ---

        logger.info("Application finishing.")

# 4. Run the main asynchronous function
if __name__ == "__main__":
    asyncio.run(main_logic())
```

**Explanation:**

1.  **`app = MCPApp(...)`**: We create the application instance, giving it a name. It doesn't do much yet besides storing the name.
2.  **`async with app.run() as agent_app:`**: This is the crucial part.
    *   **Entering the `with` block:** `app.run()` calls `app.initialize()`. This loads configuration, sets up logging, prepares the server connection manager, etc., storing everything in `app.context`.
    *   **`as agent_app`**: The initialized `app` object itself is made available as `agent_app`.
    *   **Inside the block:** Your main application logic runs here. You can access initialized resources like `agent_app.logger` and `agent_app.context`. Creating Agents like `finder_agent` within this block ensures they have access to the necessary application context (especially the server registry and connection manager defined in the config files).
    *   **Exiting the `with` block:** `app.run()` automatically calls `app.cleanup()`, which shuts down connections, flushes logs, and releases resources.
3.  **Accessing Resources:** Inside the `with` block, `agent_app.logger` gives you the application's logger, and `agent_app.context` gives you access to `context.config` (loaded settings), `context.server_registry`, `context.connection_manager`, etc.
4.  **`asyncio.run(main_logic())`**: Standard Python way to start the asynchronous program.

This structure ensures that everything needed by your agents is set up *before* they run and cleaned up *after* they finish.

### Providing Settings Programmatically (Less Common)

While loading from files is standard, you can also pass settings directly (e.g., for testing or simple scripts):

```python
# --- From: examples/mcp_basic_agent/main.py (Alternative Setup) ---
import asyncio
from mcp_agent.app import MCPApp
from mcp_agent.config import Settings, MCPSettings, MCPServerSettings # Import setting models

# Define settings directly in code
my_settings = Settings(
    mcp=MCPSettings(
        servers={
            "fetch": MCPServerSettings(command="uvx", args=["mcp-server-fetch"]),
            # ... other servers
        }
    ),
    # ... other settings like openai, logger ...
)

# Pass the settings object during MCPApp creation
app = MCPApp(name="my_prog_app", settings=my_settings)

async def main_logic():
    async with app.run() as agent_app:
        logger = agent_app.logger
        logger.info("App started with programmatic settings.")
        # ... rest of your agent logic ...

if __name__ == "__main__":
    asyncio.run(main_logic())
```

**Explanation:**

*   We import the necessary `Settings` classes from `mcp_agent.config`.
*   We create a `Settings` object (`my_settings`) and populate it directly in the code.
*   We pass this `my_settings` object to the `MCPApp` constructor using the `settings=` argument. `MCPApp` will use these settings instead of loading from files.

## Under the Hood: The Application Lifecycle

When you use `async with app.run():`, a sequence of events happens:

```mermaid
sequenceDiagram
    participant UserCode as Your Script
    participant MCPAppInstance as MCPApp
    participant ContextModule as mcp_agent.context
    participant ConfigModule as mcp_agent.config
    participant LoggerModule as mcp_agent.logging

    UserCode->>MCPAppInstance: Create MCPApp(name="my_app")
    UserCode->>MCPAppInstance: Enters 'async with app.run()'
    MCPAppInstance->>MCPAppInstance: Calls initialize()
    MCPAppInstance->>ContextModule: initialize_context(config_path=None, session_id=...)
    ContextModule->>ConfigModule: get_settings() # Loads YAML files
    ConfigModule-->>ContextModule: Return Settings object
    ContextModule->>LoggerModule: Setup logging based on settings
    ContextModule->>ContextModule: Create Context(settings, registry, conn_mgr, etc.)
    ContextModule-->>MCPAppInstance: Return initialized Context object
    MCPAppInstance->>MCPAppInstance: Store Context, mark as initialized
    MCPAppInstance-->>UserCode: Yield self (as agent_app)
    UserCode->>UserCode: Run main application logic (using agent_app.logger, agent_app.context)
    UserCode->>MCPAppInstance: Exits 'async with app.run()'
    MCPAppInstance->>MCPAppInstance: Calls cleanup()
    MCPAppInstance->>ContextModule: cleanup_context()
    ContextModule->>ContextModule: Close server connections, shutdown executor, etc.
    ContextModule->>LoggerModule: Shutdown logging
    ContextModule-->>MCPAppInstance: Cleanup complete
    MCPAppInstance-->>UserCode: Context manager finishes
```

**Key Steps:**

1.  **`__init__`**: The `MCPApp` is created, storing its name and any explicitly provided settings path or object.
2.  **`run()` -> `initialize()`**: When the `async with` block starts, `initialize()` is called.
    *   It calls `initialize_context` from `mcp_agent.context`.
    *   `initialize_context` calls `get_settings` from `mcp_agent.config` to load and merge YAML files (or use provided settings).
    *   It uses the loaded settings to configure logging.
    *   It creates the central `Context` object, initializing the `MCPServerRegistry`, `MCPConnectionManager`, and `Executor` (the task runner).
    *   The initialized `Context` is stored in the `MCPApp` instance.
3.  **`yield self`**: The `run()` context manager yields the now-initialized `MCPApp` instance back to your code as `agent_app`.
4.  **Application Logic:** Your code runs, using the `logger` and `context` provided by `agent_app`. Agents created here inherit this context.
5.  **`run()` -> `cleanup()`**: When the `async with` block finishes (normally or due to an error), `cleanup()` is called.
    *   It calls `cleanup_context` from `mcp_agent.context`.
    *   `cleanup_context` gracefully shuts down the `MCPConnectionManager` (closing server connections), stops the `Executor`, and shuts down the logging system.

**Code Glance:**

Let's look at simplified versions of the key methods in `src/mcp_agent/app.py`:

```python
# --- Simplified from: src/mcp_agent/app.py ---
import asyncio
import uuid
from contextlib import asynccontextmanager
from mcp_agent.context import Context, initialize_context, cleanup_context
from mcp_agent.config import Settings
from mcp_agent.logging.logger import get_logger

class MCPApp:
    def __init__(
        self,
        name: str = "mcp_application",
        settings: Optional[Settings] | str = None,
        # ... other args like human_input_callback ...
    ):
        self.name = name
        # Store config path/object for later use in initialize()
        self._config_or_path = settings
        # ... store other callbacks ...
        self._context: Optional[Context] = None
        self._initialized = False
        self._logger = None # Logger initialized later

    async def initialize(self):
        """Initialize the application."""
        if self._initialized:
            return

        session_id = str(uuid.uuid4()) # Unique ID for this run

        # Call the central context initializer
        self._context = await initialize_context(
            self._config_or_path,
            store_globally=True, # Make context accessible globally if needed
            session_id=session_id
        )

        # Pass callbacks provided in __init__ to the context
        self._context.human_input_handler = self._human_input_callback
        # ... set other callbacks on context ...

        self._initialized = True
        # Get the logger AFTER context (and logging) is initialized
        self.logger.info("MCPAgent initialized", data={"session_id": session_id})

    async def cleanup(self):
        """Cleanup application resources."""
        if not self._initialized:
            return
        self.logger.info("MCPAgent cleanup starting...")
        try:
            # Call the central context cleanup function
            await cleanup_context()
        except asyncio.CancelledError:
            self.logger.debug("Cleanup cancelled during shutdown")

        self._context = None
        self._initialized = False

    @asynccontextmanager
    async def run(self):
        """Run the application. Use as context manager."""
        await self.initialize() # Setup happens here
        try:
            yield self # The initialized app is yielded
        finally:
            await self.cleanup() # Teardown happens here

    # --- Properties to access context resources ---
    @property
    def context(self) -> Context:
        if self._context is None: raise RuntimeError("MCPApp not initialized...")
        return self._context

    @property
    def logger(self):
        # Initialize logger on first access after context is ready
        if self._logger is None:
            session_id = self._context.session_id if self._context else None
            self._logger = get_logger(f"mcp_agent.{self.name}", session_id=session_id)
        return self._logger

    # ... other properties like config, server_registry ...
```

The core idea is that `MCPApp` delegates the heavy lifting of setup and teardown to the `initialize_context` and `cleanup_context` functions, providing a clean and reliable way to manage the application's lifecycle via the `async with app.run()` pattern.

## Conclusion

You've learned about `MCPApp`, the central nervous system for your `mcp-agent` application:

*   It acts as the main **entry point and control center**.
*   It handles loading **configuration** from files (or programmatically).
*   It initializes crucial **shared resources** like logging and server connection management via the `Context` object.
*   It manages the application's **lifecycle** using the `async with app.run():` pattern for reliable setup and teardown.
*   It provides easy access to shared resources like the `logger` and `context` within the `run()` block.

By using `MCPApp`, you ensure your agents have the environment they need to operate correctly, without manually managing complex setup and cleanup procedures.

So far, we've primarily focused on individual agents performing tasks. But what if you need to coordinate multiple agents or steps in a specific sequence, potentially across different machines? That's where **Workflows** come in. Let's explore them next!

**Next:** [Chapter 6: Workflows](06_workflows.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)