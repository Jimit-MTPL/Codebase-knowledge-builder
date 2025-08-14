# Chapter 1: Agent - Your Specialized Virtual Employee

Welcome to the `mcp-agent` tutorial! We're excited to help you get started. This framework is designed to make building sophisticated AI assistants easier by breaking down complex tasks into smaller, manageable parts handled by specialized units.

In this first chapter, we'll introduce the most fundamental concept in `mcp-agent`: the **Agent**.

## Motivation: Why Do We Need Agents?

Imagine you want to build an AI assistant. You could try to build one giant AI brain that knows how to do *everything* – search the web, read files, do math, write code, summarize text, etc. But that can get complicated quickly!

A better approach is often to create specialized "virtual employees," each trained for a specific role.
*   One employee might be great at searching the web.
*   Another might be an expert mathematician.
*   A third might be skilled at reading and writing files on your computer.

This is exactly what the `Agent` abstraction helps you do in `mcp-agent`. An Agent is like a specialized virtual employee you can create and assign tasks to.

## What is an Agent?

Think of an `Agent` as the basic worker unit in the `mcp-agent` framework. Each Agent has two main characteristics:

1.  **Name:** A unique identifier for the agent (e.g., `math_expert`, `web_searcher`, `file_manager`).
2.  **Instruction:** This defines the Agent's persona, goal, or role. It's like giving your virtual employee their job description (e.g., "You are an expert mathematician," "You are a helpful assistant that can search the web," "You are skilled at reading and writing files.").

But just having a name and a job description isn't enough. An employee needs tools to do their job!

## Giving Agents Tools (Capabilities)

An Agent becomes useful when you give it **capabilities** – access to tools it can use to perform its tasks. There are two main ways to equip an Agent with tools:

1.  **MCP Servers:** These are separate processes that provide specific functionalities, like accessing the internet, interacting with your file system, or connecting to databases. We'll dive deeper into these in [Chapter 3: MCP Server Interaction](03_mcp_server_interaction.md). For now, just think of them as pre-built toolkits you can connect your Agent to.
2.  **Local Python Functions:** You can give an Agent access to standard Python functions you write directly in your code. This is great for tasks that don't require external services, like performing calculations or manipulating text.

So, an Agent is essentially a **named entity with a specific goal (instruction) and access to a set of tools (servers or functions)** needed to achieve that goal.

## Creating Your First Agents

Let's see how to create Agents in code.

### Example 1: A Math Agent with Local Functions

Imagine we need an Agent that's really good at math. We can define some Python functions for basic calculations and give the Agent access to them.

```python
# --- From: examples/functions/main.py (Simplified) ---
import asyncio
from mcp_agent.agents.agent import Agent

# Define simple Python functions to be used as tools
def add_numbers(a: int, b: int) -> int:
    """Adds two numbers."""
    print(f"Math expert is adding {a} and {b}")
    return a + b

def multiply_numbers(a: int, b: int) -> int:
    """Multiplies two numbers."""
    print(f"Math expert is multiplying {a} and {b}")
    return a * b

async def main():
    # Create the Agent
    math_agent = Agent(
        name="math_agent",
        instruction="You are an expert in mathematics...", # Shortened instruction
        functions=[add_numbers, multiply_numbers], # Give it our math functions
    )

    # Use the agent (we'll learn how to make it *do* things later)
    async with math_agent:
        print(f"Created agent: {math_agent.name}")
        # Listing tools shows what the agent can do
        tools = await math_agent.list_tools()
        print("Math Agent Tools:", [tool.name for tool in tools.tools])

if __name__ == "__main__":
    asyncio.run(main())
```

**Explanation:**

1.  We define two simple Python functions: `add_numbers` and `multiply_numbers`. Notice the docstrings – `mcp-agent` uses these to understand what the function does!
2.  We create an `Agent` instance.
    *   `name="math_agent"`: We give it a clear name.
    *   `instruction="..."`: We tell it its role (being a math expert).
    *   `functions=[add_numbers, multiply_numbers]`: We pass the list of Python functions we want this Agent to be able to use as tools.
3.  When we run this, the `math_agent` is created. The `list_tools()` call would show that it has access to `add_numbers` and `multiply_numbers`.

**Example Output (Conceptual):**

```
Created agent: math_agent
Math Agent Tools: ['add_numbers', 'multiply_numbers']
```

### Example 2: A Finder Agent with MCP Servers

Now, let's create an Agent that needs to access external resources like the internet and your computer's files. We'll connect it to pre-defined MCP Servers.

```python
# --- From: examples/mcp_basic_agent/main.py (Simplified) ---
import asyncio
from mcp_agent.agents.agent import Agent
from mcp_agent.app import MCPApp # Needed for server connections

# Assume MCPApp is set up to know about 'fetch' and 'filesystem' servers
app = MCPApp(name="mcp_basic_agent")

async def main():
    async with app.run() as agent_app: # MCPApp context needed for servers
        # Create the Agent
        finder_agent = Agent(
            name="finder",
            instruction="You are an agent that can find information...", # Shortened
            server_names=["fetch", "filesystem"], # Connect to these servers
        )

        # Use the agent
        async with finder_agent:
            print(f"Created agent: {finder_agent.name}")
            # Listing tools shows tools provided by the connected servers
            tools = await finder_agent.list_tools()
            print("Finder Agent Tools:", [tool.name for tool in tools.tools])

if __name__ == "__main__":
    asyncio.run(main())

```

**Explanation:**

1.  We create another `Agent` instance.
    *   `name="finder"`: A name describing its function.
    *   `instruction="..."`: Its goal is to find information.
    *   `server_names=["fetch", "filesystem"]`: Instead of local functions, we provide a list of MCP server names. `mcp-agent` needs to be configured (usually via `MCPApp` and configuration files, covered later) to know how to connect to servers named `fetch` (for getting web pages) and `filesystem` (for accessing local files).
2.  When this agent starts, it connects to the specified servers. The `list_tools()` call would now show the tools provided *by those servers* (e.g., `fetch_url`, `read_file`, `list_directory`).

**Example Output (Conceptual):**

```
Created agent: finder
Finder Agent Tools: ['fetch_url', 'read_file', 'list_directory', ...] # Tools from fetch & filesystem servers
```

*Note:* Creating an Agent and giving it tools makes it *capable*, but we haven't asked it to *think* or *perform a task* yet. That's where the [AugmentedLLM](02_augmentedllm.md) comes in, which we'll cover in the next chapter.

## Under the Hood: How Does an Agent Work?

You don't need to know the deep internals to use Agents, but a basic understanding can be helpful.

When you create an `Agent`:

1.  **Initialization:** It stores its `name` and `instruction`.
2.  **Tool Connection:** It prepares to connect to the specified `server_names` or registers the provided `functions`. Internally, it uses a component called `MCPAggregator` (from `src/mcp_agent/mcp/mcp_aggregator.py`) which is responsible for managing connections to *multiple* sources of tools (servers or functions) and presenting them as a single, unified set of capabilities.
3.  **Readiness:** When you use the agent (often within an `async with agent:` block), it establishes the actual connections to the servers (if needed and not already persistent).

Let's visualize listing tools:

```mermaid
sequenceDiagram
    participant User
    participant MyAgent as Agent (e.g., finder_agent)
    participant Aggregator as MCPAggregator (internal)
    participant FetchServer as MCP Server ('fetch')
    participant FileServer as MCP Server ('filesystem')

    User->>MyAgent: Create Agent(name='finder', instruction='...', server_names=['fetch', 'filesystem'])
    MyAgent->>Aggregator: Initialize with ['fetch', 'filesystem']
    User->>MyAgent: list_tools()
    MyAgent->>Aggregator: list_tools()
    Aggregator->>FetchServer: list_tools()
    FetchServer-->>Aggregator: ['fetch_url', ...]
    Aggregator->>FileServer: list_tools()
    FileServer-->>Aggregator: ['read_file', 'list_directory', ...]
    Aggregator-->>MyAgent: Combined tools: ['fetch_url', ..., 'read_file', ...]
    MyAgent-->>User: ListToolsResult(...)
```

**Code Glance:**

Looking at the source code (`src/mcp_agent/agents/agent.py`), the `Agent` class is initialized like this (simplified):

```python
# --- From: src/mcp_agent/agents/agent.py (Simplified) ---
class Agent(MCPAggregator): # Inherits from MCPAggregator!
    def __init__(
        self,
        name: str,
        instruction: str | Callable[[Dict], str] = "You are a helpful agent.",
        server_names: List[str] = None,
        functions: List[Callable] = None,
        # ... other parameters ...
    ):
        # Call the MCPAggregator's init to handle server connections
        super().__init__(
            server_names=server_names or [],
            # ... other parameters ...
            name=name, # Pass the name down
        )
        # Store agent-specific properties
        self.name = name
        self.instruction = instruction
        self.functions = functions or []

        # Prepare local functions to be treated as tools
        self._function_tool_map: Dict[str, FastTool] = {}
        for function in self.functions:
            tool: FastTool = FastTool.from_function(function) # Converts Python function to a Tool
            self._function_tool_map[tool.name] = tool
        # ... rest of initialization ...
```

And when you call `list_tools`, it combines tools from the servers (via `MCPAggregator`) and its local functions:

```python
# --- From: src/mcp_agent/agents/agent.py (Simplified) ---
    async def list_tools(self) -> ListToolsResult:
        # Get tools from connected servers first (using MCPAggregator's method)
        result = await super().list_tools()

        # Add local function tools to the list
        for tool in self._function_tool_map.values():
            result.tools.append(
                Tool( # Create the standard Tool description
                    name=tool.name,
                    description=tool.description,
                    inputSchema=tool.parameters,
                )
            )
        # (It also adds a tool for human input if configured)

        return result # Return the combined list
```

The key takeaway is that the `Agent` acts as a coordinator, defining its role and using the `MCPAggregator` to manage the actual connections and interactions with its tools, whether they are remote servers or local functions.

## Conclusion

You've learned about the core `Agent` concept in `mcp-agent`:

*   Agents are like specialized virtual employees.
*   They are defined by a `name` and an `instruction` (their role/goal).
*   They gain capabilities (tools) by connecting to MCP `servers` or being given local Python `functions`.
*   They provide a way to structure complex AI tasks into smaller, manageable units.

Now that we know how to create these specialized workers and give them tools, how do we actually make them *think* and *use* those tools to accomplish tasks based on their instructions? That's where the brain of the operation comes in: the **AugmentedLLM**.

Let's move on to the next chapter to explore how Large Language Models power our Agents!

**Next:** [Chapter 2: AugmentedLLM](02_augmentedllm.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)