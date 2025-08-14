# Chapter 2: AugmentedLLM - The Agent's Brain

In [Chapter 1: Agent](01_agent.md), we learned how to create specialized "virtual employees" called Agents, define their roles with instructions, and give them tools (MCP servers or local functions). We built a `math_agent` that knows how to add and multiply, and a `finder_agent` that can access web pages and files.

But just having an Agent with tools isn't enough. How does the Agent actually *think*? How does it understand a request like "Add 5 and 3, then multiply by 2" and know *which* tools to use in *what order*?

This is where the **AugmentedLLM** comes in. It's the component that acts like the Agent's "brain" and its skilled assistant, handling all communication with a powerful Large Language Model (LLM) and coordinating the use of the Agent's tools.

## Motivation: Giving Agents Thinking Power

Imagine you ask our `math_agent`: "What is 5 plus 3, multiplied by 4?".

The Agent itself just holds the instructions ("You are a math expert...") and knows about the `add_numbers` and `multiply_numbers` tools. It doesn't inherently understand how to break down the request or execute the steps.

We need a way to:

1.  Send the user's request *and* the Agent's instructions to an LLM (like OpenAI's GPT-4 or Anthropic's Claude).
2.  Let the LLM figure out it needs to call `add_numbers(5, 3)`.
3.  Actually *run* the `add_numbers` function via the Agent.
4.  Tell the LLM the result was `8`.
5.  Let the LLM figure out the next step is `multiply_numbers(8, 4)`.
6.  Run the `multiply_numbers` function.
7.  Tell the LLM the result was `32`.
8.  Get the final answer "32" from the LLM.

The `AugmentedLLM` is the component responsible for managing this entire cycle.

## What is an AugmentedLLM?

Think of the `AugmentedLLM` as the **Agent's dedicated communication manager and tool coordinator**. It connects to a specific LLM provider (like OpenAI, Anthropic, Azure, Bedrock) and handles the back-and-forth conversation.

It's "augmented" because it does more than just pass messages:

1.  **Sends Prompts:** It takes the user's request, combines it with the Agent's instructions and tool descriptions, and sends it to the LLM.
2.  **Interprets Responses:** It receives the LLM's answer.
3.  **Detects Tool Use:** It figures out if the LLM wants to use one of the Agent's tools. Modern LLMs are trained to signal this in a specific format.
4.  **Executes Tools:** If the LLM wants to use a tool, the `AugmentedLLM` asks the `Agent` to execute it (using its connected MCP servers or local functions).
5.  **Feeds Back Results:** It takes the result from the tool execution and sends it back to the LLM so it can continue processing the request.
6.  **Repeats:** It continues this cycle until the LLM provides a final answer to the user's original request.

It's like having a super-smart assistant who talks to the "big brain" (the LLM) and directs the "hands" (the Agent's tools) based on the brain's instructions.

## How to Use AugmentedLLM

Using an `AugmentedLLM` is straightforward. You typically "attach" it to an existing `Agent`. `mcp-agent` provides specific implementations for different LLM providers.

### Example 1: Making the Math Agent Calculate

Let's revisit our `math_agent` from Chapter 1 and make it actually perform the calculation "Add 2 and 3, then multiply the result by 4."

```python
# --- From: examples/functions/main.py (Simplified) ---
import asyncio
from mcp_agent.agents.agent import Agent
# Import the specific AugmentedLLM for OpenAI
from mcp_agent.workflows.llm.augmented_llm_openai import OpenAIAugmentedLLM

# --- Assume add_numbers and multiply_numbers are defined as before ---
def add_numbers(a: int, b: int) -> int:
    """Adds two numbers."""
    print(f"DEBUG: Calling add_numbers({a}, {b})")
    return a + b

def multiply_numbers(a: int, b: int) -> int:
    """Multiplies two numbers."""
    print(f"DEBUG: Calling multiply_numbers({a}, {b})")
    return a * b

async def main():
    math_agent = Agent(
        name="math_agent",
        instruction="You are an expert mathematician...", # Shortened
        functions=[add_numbers, multiply_numbers],
    )

    # --- New part: Using AugmentedLLM ---
    async with math_agent: # Activate the agent
        print(f"Agent '{math_agent.name}' activated.")

        # 1. Attach an LLM brain (specifically OpenAI's)
        llm = await math_agent.attach_llm(OpenAIAugmentedLLM)
        print(f"Attached LLM: {type(llm).__name__}")

        # 2. Ask the LLM (via the agent) to generate a response
        user_request = "Add 2 and 3, then multiply the result by 4."
        print(f"Sending request: '{user_request}'")
        result = await llm.generate_str(message=user_request)

        # 3. Print the final result from the LLM
        print(f"LLM Final Answer: {result}")

if __name__ == "__main__":
    # NOTE: You need an OpenAI API key configured for this to run.
    # See Settings & Configuration chapter for details.
    try:
        asyncio.run(main())
    except Exception as e:
        print(f"An error occurred: {e}")
        print("Please ensure your LLM provider (e.g., OpenAI) is configured correctly.")

```

**Explanation:**

1.  **`attach_llm(OpenAIAugmentedLLM)`:** We tell the `math_agent` to use the `OpenAIAugmentedLLM`. This creates an instance of the augmented LLM, linking it to the agent's tools (`add_numbers`, `multiply_numbers`).
2.  **`llm.generate_str(...)`:** This is the core command. We give it the user's request. Behind the scenes, `generate_str` triggers the communication cycle:
    *   Sends the request, agent instructions, and tool details to OpenAI.
    *   OpenAI likely responds asking to use `add_numbers(2, 3)`.
    *   `AugmentedLLM` sees this, calls the `add_numbers` function via the `Agent`.
    *   `AugmentedLLM` sends the result (`5`) back to OpenAI.
    *   OpenAI responds asking to use `multiply_numbers(5, 4)`.
    *   `AugmentedLLM` calls the `multiply_numbers` function via the `Agent`.
    *   `AugmentedLLM` sends the result (`20`) back to OpenAI.
    *   OpenAI gives the final answer.
3.  **Final Answer:** The `result` variable holds the final text response from the LLM (e.g., "The result is 20.").

**Example Output (Conceptual):**

```
Agent 'math_agent' activated.
Attached LLM: OpenAIAugmentedLLM
Sending request: 'Add 2 and 3, then multiply the result by 4.'
DEBUG: Calling add_numbers(2, 3)  # Tool executed by Agent
DEBUG: Calling multiply_numbers(5, 4) # Tool executed by Agent
LLM Final Answer: The result is 20.
```

### Example 2: Making the Finder Agent Fetch a URL

Similarly, we can power the `finder_agent` from Chapter 1.

```python
# --- From: examples/mcp_basic_agent/main.py (Simplified) ---
import asyncio
from mcp_agent.app import MCPApp # Needed for server connections
from mcp_agent.agents.agent import Agent
# Import the specific AugmentedLLM (can use OpenAI, Anthropic, etc.)
from mcp_agent.workflows.llm.augmented_llm_openai import OpenAIAugmentedLLM
# from mcp_agent.workflows.llm.augmented_llm_anthropic import AnthropicAugmentedLLM

# Assume MCPApp is set up to know about 'fetch' and 'filesystem' servers
# See Chapter 4: Settings & Configuration for details.
app = MCPApp(name="mcp_basic_agent")

async def main():
    async with app.run() as agent_app: # MCPApp context needed for servers
        finder_agent = Agent(
            name="finder",
            instruction="You are an agent that can find information...", # Shortened
            server_names=["fetch", "filesystem"], # Connect to these servers
        )

        async with finder_agent:
            print(f"Agent '{finder_agent.name}' activated.")

            # Attach the LLM brain
            # llm = await finder_agent.attach_llm(AnthropicAugmentedLLM) # Or Anthropic...
            llm = await finder_agent.attach_llm(OpenAIAugmentedLLM) # Using OpenAI here
            print(f"Attached LLM: {type(llm).__name__}")

            # Ask it to fetch a URL (will require using the 'fetch' server)
            user_request = "Print the first paragraph of https://modelcontextprotocol.io/introduction"
            print(f"Sending request: '{user_request}'")
            result = await llm.generate_str(message=user_request)

            print(f"LLM Final Answer:\n{result}")

if __name__ == "__main__":
    # NOTE: Requires LLM API key AND MCP server setup.
    try:
        asyncio.run(main())
    except Exception as e:
        print(f"An error occurred: {e}")
        print("Ensure LLM provider and MCP servers (fetch, filesystem) are configured.")
```

**Explanation:**

The flow is similar, but this time the tool use involves an MCP server:

1.  **`attach_llm(...)`:** Connects the LLM brain to the `finder_agent`.
2.  **`llm.generate_str(...)`:** Starts the cycle.
    *   Sends request, instructions, and details of tools like `fetch_url` (from the `fetch` server) and `read_file` (from the `filesystem` server) to the LLM.
    *   LLM likely asks to use `fetch_url(url='https://modelcontextprotocol.io/introduction')`.
    *   `AugmentedLLM` receives this request.
    *   It asks the `finder_agent` to call the `fetch_url` tool.
    *   The `finder_agent` communicates with the running `fetch` MCP server to perform the action. (We'll see more about this in [Chapter 3: MCP Server Interaction](03_mcp_server_interaction.md)).
    *   The `fetch` server returns the content of the webpage.
    *   The `finder_agent` passes this back to the `AugmentedLLM`.
    *   `AugmentedLLM` sends the fetched content back to the LLM.
    *   The LLM processes the content and generates the final answer (the first paragraph).
3.  **Final Answer:** The `result` contains the text extracted by the LLM.

**Example Output (Conceptual):**

```
Agent 'finder' activated.
Attached LLM: OpenAIAugmentedLLM
Sending request: 'Print the first paragraph of https://modelcontextprotocol.io/introduction'
# (Debug logs might show communication with the fetch server)
LLM Final Answer:
Today, we're open-sourcing the Model Context Protocol (MCP), a new standard for connecting AI assistants to the systems where data lives, including content repositories, business tools, and development environments.
```

## Under the Hood: The Generation Cycle

Let's visualize the interaction flow when you call `llm.generate_str()`:

```mermaid
sequenceDiagram
    participant User
    participant MyAgent as Agent (e.g., math_agent)
    participant MyAugLLM as AugmentedLLM (e.g., OpenAIAugmentedLLM)
    participant LLMProvider as LLM (e.g., OpenAI API)
    participant Tool as Tool (MCP Server or Local Fn)

    User->>MyAgent: Create Agent + Tools
    User->>MyAgent: Attach LLM
    MyAgent->>MyAugLLM: Initialize with Agent's tools
    User->>MyAugLLM: generate_str("Add 2+3, multiply by 4")

    loop Interaction Cycle
        MyAugLLM->>LLMProvider: Send messages (incl. request, instructions, history, tools)
        LLMProvider-->>MyAugLLM: Response (e.g., "Need tool 'add_numbers(2, 3)'")

        alt LLM requests tool use
            MyAugLLM->>MyAgent: Request tool call ('add_numbers', {a: 2, b: 3})
            MyAgent->>Tool: Execute add_numbers(2, 3)
            Tool-->>MyAgent: Return result (5)
            MyAgent-->>MyAugLLM: Tool result (5)
            MyAugLLM->>LLMProvider: Send tool result back to LLM
        else LLM provides final answer
            MyAugLLM-->>User: Return final answer
            break
        end
    end

```

The `AugmentedLLM` acts as the central loop controller. It keeps talking to the `LLMProvider` until the task is done or a limit is reached. When the LLM needs a tool, the `AugmentedLLM` pauses the LLM conversation, interacts with the `Agent` to get the tool executed, and then resumes the conversation with the LLM, providing the tool's output.

**Code Glance:**

Looking at the base class `src/mcp_agent/workflows/llm/augmented_llm.py`, the core logic involves making requests to the LLM provider and handling tool calls. Specific implementations like `src/mcp_agent/workflows/llm/augmented_llm_openai.py` handle the provider-specific details.

Here's a highly simplified conceptual look at the `generate` loop inside an `AugmentedLLM` like `OpenAIAugmentedLLM`:

```python
# --- Simplified concept from augmented_llm_openai.py ---
class OpenAIAugmentedLLM(AugmentedLLM):
    async def generate(self, message, request_params=None):
        # ... setup messages, tools, parameters ...
        messages = self._prepare_initial_messages(message, request_params)
        available_tools = await self.aggregator.list_tools() # Get tools from Agent

        responses = []
        for i in range(request_params.max_iterations):
            # 1. Call the LLM Provider (e.g., OpenAI API)
            llm_response = await self.executor.execute(
                openai_client.chat.completions.create,
                model=model,
                messages=messages,
                tools=available_tools # Tell LLM what tools it can use
                # ... other params ...
            )

            # Process the LLM's response
            choice = llm_response.choices[0]
            response_message = choice.message
            responses.append(response_message)
            messages.append(self.convert_message_to_message_param(response_message)) # Add LLM response to history

            # 2. Check if LLM wants to use tools
            if choice.finish_reason == "tool_calls" and response_message.tool_calls:
                tool_results_messages = []
                # Potentially multiple tool calls requested in parallel
                for tool_call in response_message.tool_calls:
                    # 3. Execute the requested tool via the Agent
                    tool_result_msg = await self.execute_tool_call(tool_call)
                    if tool_result_msg:
                        tool_results_messages.append(tool_result_msg)

                # 4. Add tool results to message history for next LLM call
                messages.extend(tool_results_messages)
                # Continue the loop to let LLM process tool results

            else:
                # LLM finished or stopped for other reasons
                break # Exit the loop

        # ... update history if needed ...
        return responses # Return all messages generated by the LLM
```

The key parts are: calling the LLM API (`openai_client.chat.completions.create`), checking the `finish_reason`, and if it's `tool_calls`, calling `self.execute_tool_call` (which internally uses `self.aggregator.call_tool` -> the Agent's tool execution mechanism), and adding the results back into the `messages` list for the next iteration.

## Conclusion

The `AugmentedLLM` is the crucial component that bridges the gap between an Agent's defined role/tools and the reasoning power of a Large Language Model.

You've learned:

*   Why we need `AugmentedLLM`: To manage the complex cycle of LLM interaction and tool use.
*   What it does: Sends prompts, interprets responses, detects and executes tool calls via the Agent, and manages the conversation flow.
*   How to use it: Attach a specific implementation (like `OpenAIAugmentedLLM`) to an `Agent` using `agent.attach_llm()` and then use `llm.generate_str()` to get results.
*   The internal cycle: A loop of LLM calls interspersed with tool executions coordinated by the `AugmentedLLM`.

Now that we understand how Agents define their capabilities and how `AugmentedLLM` lets them *use* those capabilities by interacting with an LLM, let's dive deeper into how Agents actually talk to their tools, especially the remote MCP Servers.

**Next:** [Chapter 3: MCP Server Interaction](03_mcp_server_interaction.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)