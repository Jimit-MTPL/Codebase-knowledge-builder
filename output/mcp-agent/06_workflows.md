# Chapter 6: Workflows - Orchestrating Agent Teamwork

In [Chapter 5: MCPApp](05_mcpapp.md), we saw how `MCPApp` acts as the control center, initializing our application and setting the stage for our agents. We've learned how to create individual [Agents](01_agent.md), give them brains with [AugmentedLLM](02_augmentedllm.md), connect them to tools via [MCP Server Interaction](03_mcp_server_interaction.md), and manage everything using [Settings & Configuration](04_settings___configuration.md).

So far, we've mostly focused on tasks that a single agent can handle with one request to its LLM brain. But what about more complex problems? What if a task requires multiple steps, needs input from several specialized agents, or involves refining an answer based on feedback?

Imagine trying to write a detailed research report. You wouldn't just ask one person to do everything instantly. You might need:
*   Someone to search for sources (like a `finder_agent`).
*   Someone to read and summarize those sources.
*   Someone to write a first draft.
*   Someone else to review and critique the draft.
*   The writer to revise the draft based on the critique.

Managing this kind of collaboration between agents requires coordination. This is where **Workflows** come in.

## Motivation: Beyond Single Agent Tasks

Simple tasks often fit a single request-response pattern: ask an agent, get an answer. But many real-world problems are more involved:

*   **Routing:** "Is this a math question or a general knowledge question? Send it to the right expert."
*   **Multi-Step Plans:** "To generate that report, first find data, then analyze it, then summarize it."
*   **Parallel Processing:** "Let's get opinions from three different experts on this topic and combine their insights."
*   **Refinement:** "Write a draft, get feedback, revise, get feedback, revise... until it's good enough."
*   **Collaboration:** "Let the booking agent handle the flight, then pass the details to the confirmation agent."

Trying to code these complex interactions manually for every scenario would be difficult and repetitive. `mcp-agent` provides **Workflows** as pre-built patterns or strategies to structure these common types of agent coordination.

## What are Workflows?

Think of Workflows as **high-level strategies for agent teamwork**. They are pre-defined patterns that orchestrate how multiple agents (or multiple interactions with a single agent's LLM brain) work together to achieve a complex goal that goes beyond a single request-response cycle.

They provide structure and handle the logic for common agentic patterns, making it easier for you to build sophisticated multi-agent systems.

## Types of Workflows in `mcp-agent`

`mcp-agent` offers several built-in workflow patterns:

1.  **`Router` (`LLMRouter`, `EmbeddingRouter`)**
    *   **Analogy:** A smart receptionist or switchboard operator.
    *   **Purpose:** Examines an incoming request and directs it to the most appropriate agent, function, or server based on the request's content.
    *   **Example Use Case:** A customer support system routing queries about "billing" to the billing agent and queries about "technical issues" to the support agent.

2.  **`Orchestrator`**
    *   **Analogy:** A project manager.
    *   **Purpose:** Dynamically creates a plan (a sequence of steps) to achieve a complex objective. It then executes the plan, assigning different steps or tasks to the most suitable agents from a pool of available workers, potentially running tasks in parallel within a step.
    *   **Example Use Case:** Generating a complex market analysis report by first using a `web_search_agent` to find data, then a `data_analysis_agent` to process it, and finally a `report_writer_agent` to summarize the findings.

3.  **`ParallelLLM`**
    *   **Analogy:** A brainstorming team or a panel of judges.
    *   **Purpose:** Sends the same request to multiple agents (or functions) simultaneously (fan-out) and then uses another agent to aggregate or synthesize their responses (fan-in).
    *   **Example Use Case:** Getting three different reviews of a short story (e.g., grammar check, plot check, style check) and then combining them into a single feedback report.

4.  **`EvaluatorOptimizer`**
    *   **Analogy:** A writer-editor pair.
    *   **Purpose:** Implements an iterative refinement loop. One agent (the "optimizer") generates an output, and another agent (the "evaluator") critiques it based on defined criteria. The optimizer then revises its output based on the feedback. This repeats until the output meets a desired quality level.
    *   **Example Use Case:** Automatically drafting and refining a cover letter. The optimizer writes a draft, the evaluator checks it for clarity, relevance, and tone, and the optimizer revises it based on the feedback until the evaluator gives it a high rating.

5.  **`Swarm`**
    *   **Analogy:** An interactive team meeting or a customer service call flow.
    *   **Purpose:** Enables agents to interactively collaborate and transfer tasks between themselves based on the conversation flow or specific triggers. Agents in a swarm can call functions that explicitly transfer control to another agent.
    *   **Example Use Case:** An airline customer service bot where a `triage_agent` first understands the customer's need, then transfers them to a specialized `booking_agent` or `cancellation_agent` to handle the specific request, potentially involving human input steps.

These workflows provide powerful building blocks for creating advanced AI applications.

## Using Workflows: Simple Examples

Let's look at how to use a couple of these workflows. We'll assume you have an `MCPApp` set up as shown in [Chapter 5: MCPApp](05_mcpapp.md) and necessary configurations (like OpenAI API key) in place ([Chapter 4: Settings & Configuration](04_settings___configuration.md)).

### Example 1: `EvaluatorOptimizer` - Refining a Sentence

Let's create a workflow to make a sentence simpler and clearer. We need two agents: one to write/rewrite (optimizer) and one to critique (evaluator).

```python
# --- Simplified from: examples/workflow_evaluator_optimizer/main.py ---
import asyncio
from mcp_agent.app import MCPApp
from mcp_agent.agents.agent import Agent
from mcp_agent.workflows.llm.augmented_llm_openai import OpenAIAugmentedLLM
from mcp_agent.workflows.evaluator_optimizer.evaluator_optimizer import (
    EvaluatorOptimizerLLM,
    QualityRating, # Enum: POOR, FAIR, GOOD, EXCELLENT
)

app = MCPApp(name="sentence_refiner")

async def main():
    async with app.run() as agent_app:
        logger = agent_app.logger

        # 1. Define the Optimizer Agent (Writer/Rewriter)
        optimizer_agent = Agent(
            name="optimizer",
            instruction="You rewrite sentences to be simple and clear.",
        )

        # 2. Define the Evaluator Agent (Critiquer)
        evaluator_agent = Agent(
            name="evaluator",
            instruction="""Evaluate the sentence based on simplicity and clarity.
            Rate it: POOR, FAIR, GOOD, or EXCELLENT.
            Provide feedback on how to make it simpler or clearer.
            State if improvement is needed (true/false).
            Respond ONLY with the structured JSON requested by EvaluatorOptimizerLLM.""",
            # Note: Real evaluator needs careful instructions for JSON output
        )

        # 3. Create the EvaluatorOptimizer Workflow
        #    - Needs the optimizer and evaluator agents.
        #    - Needs a factory to create LLM brains for these agents.
        #    - Needs a target quality level.
        eval_opt_workflow = EvaluatorOptimizerLLM(
            optimizer=optimizer_agent,
            evaluator=evaluator_agent,
            llm_factory=OpenAIAugmentedLLM, # Use OpenAI for both agents
            min_rating=QualityRating.EXCELLENT, # Keep refining until EXCELLENT
            max_refinements=3, # Stop after 3 tries anyway
        )

        # 4. Run the workflow
        original_sentence = "The utilization of sophisticated methodologies facilitated the project's successful culmination."
        logger.info(f"Original: {original_sentence}")

        # generate_str triggers the refine loop
        refined_sentence = await eval_opt_workflow.generate_str(
            message=f"Rewrite this sentence: {original_sentence}"
        )

        logger.info(f"Refined: {refined_sentence}")
        # Log refinement history (optional)
        # logger.info("Refinement History:", data=eval_opt_workflow.refinement_history)

if __name__ == "__main__":
    asyncio.run(main())
```

**Explanation:**

1.  **Optimizer Agent:** Its job is just to rewrite sentences clearly.
2.  **Evaluator Agent:** Its job is to critique the optimizer's output based on simplicity and clarity, providing a rating and feedback *in a specific format* the workflow expects (this is important!).
3.  **`EvaluatorOptimizerLLM`:** We create the workflow, passing in the two agents, the `OpenAIAugmentedLLM` factory (so it knows how to give the agents brains), and the stopping conditions (`min_rating` and `max_refinements`).
4.  **`generate_str`:** Calling this method on the workflow object starts the process:
    *   It asks the `optimizer_agent` (using its LLM brain) to rewrite the sentence.
    *   It takes the result and asks the `evaluator_agent` (using its LLM brain) to critique it.
    *   If the critique's rating is below `EXCELLENT` and `needs_improvement` is true, it sends the critique back to the `optimizer_agent` asking for a revision.
    *   This loop continues until the rating is `EXCELLENT` or `max_refinements` is reached.
    *   It returns the best response achieved.

**Example Output (Conceptual):**

```
INFO: Original: The utilization of sophisticated methodologies facilitated the project's successful culmination.
# ... internal logs showing optimizer/evaluator calls ...
INFO: Refined: Using advanced methods helped finish the project successfully.
```

### Example 2: `Router` - Directing Simple Questions

Let's create a workflow that sends math questions to a `math_agent` and other questions to a `general_agent`.

```python
# --- Simplified from: examples/workflow_router/main.py ---
import asyncio
from mcp_agent.app import MCPApp
from mcp_agent.agents.agent import Agent
from mcp_agent.workflows.llm.augmented_llm_openai import OpenAIAugmentedLLM
from mcp_agent.workflows.router.router_llm import LLMRouter

app = MCPApp(name="simple_router")

# A simple math function tool
def add(a: int, b: int) -> int:
    """Adds two numbers."""
    return a + b

async def main():
    async with app.run() as agent_app:
        logger = agent_app.logger

        # 1. Define Agents
        math_agent = Agent(
            name="math_solver",
            instruction="You are an expert calculator. You only solve math problems.",
            functions=[add], # Give it the add tool
        )
        general_agent = Agent(
            name="general_assistant",
            instruction="You are a helpful general assistant. Answer general questions.",
            # No specific tools needed for simple QA
        )

        # 2. Create the Router Workflow
        #    - Needs an LLM to make the routing decision.
        #    - Needs the list of possible destinations (our agents).
        router_workflow = LLMRouter(
            llm=OpenAIAugmentedLLM(), # Use OpenAI to decide routing
            agents=[math_agent, general_agent],
        )

        # 3. Route a math question
        query1 = "What is 5 plus 7?"
        logger.info(f"Routing query: '{query1}'")
        # route_to_agent finds the best agent(s)
        routing_results1 = await router_workflow.route_to_agent(request=query1, top_k=1)

        if routing_results1:
            chosen_agent = routing_results1[0].result # The Agent object
            confidence = routing_results1[0].confidence
            logger.info(f"Routed to: {chosen_agent.name} (Confidence: {confidence})")

            # Optional: Use the chosen agent
            # async with chosen_agent:
            #    llm = await chosen_agent.attach_llm(OpenAIAugmentedLLM)
            #    answer = await llm.generate_str(query1)
            #    logger.info(f"Answer from {chosen_agent.name}: {answer}")
        else:
            logger.warning("Router could not determine destination.")

        # 4. Route a general question
        query2 = "What is the capital of France?"
        logger.info(f"Routing query: '{query2}'")
        routing_results2 = await router_workflow.route_to_agent(request=query2, top_k=1)

        if routing_results2:
            chosen_agent = routing_results2[0].result
            confidence = routing_results2[0].confidence
            logger.info(f"Routed to: {chosen_agent.name} (Confidence: {confidence})")
        else:
            logger.warning("Router could not determine destination.")


if __name__ == "__main__":
    asyncio.run(main())
```

**Explanation:**

1.  **Define Agents:** We create a `math_solver` with an `add` function and a `general_assistant`.
2.  **`LLMRouter`:** We create the router workflow. We give it an `OpenAIAugmentedLLM` instance which it will use internally to analyze the request and decide which destination is best. We also provide the list of `agents` it can choose from.
3.  **`route_to_agent`:** We call this method with the user's query.
    *   The `LLMRouter` sends the query and descriptions of the available agents (`math_solver` and `general_assistant`) to its internal LLM.
    *   It asks the LLM to choose the best agent(s) (up to `top_k`).
    *   The LLM responds with its choice (e.g., "math_solver") and confidence.
    *   `route_to_agent` returns a list of `LLMRouterResult` objects, containing the chosen `Agent` object, confidence, and reasoning.
4.  **Using the Result:** We check the result and print which agent was chosen. We could then proceed to use that specific agent to actually answer the query.

**Example Output (Conceptual):**

```
INFO: Routing query: 'What is 5 plus 7?'
INFO: Routed to: math_solver (Confidence: high)
INFO: Routing query: 'What is the capital of France?'
INFO: Routed to: general_assistant (Confidence: high)
```

## Under the Hood: How Workflows Operate

Many workflows, like `EvaluatorOptimizer`, `Orchestrator`, `ParallelLLM`, and `LLMRouter`, are often implemented as specialized subclasses or wrappers around the basic [AugmentedLLM](02_augmentedllm.md). They override or extend the `generate` method to implement their specific coordination logic.

Let's visualize the `EvaluatorOptimizer` loop:

```mermaid
sequenceDiagram
    participant User
    participant EvalOptWF as EvaluatorOptimizerLLM
    participant Optimizer as Optimizer Agent's LLM
    participant Evaluator as Evaluator Agent's LLM

    User->>EvalOptWF: generate_str("Rewrite this sentence: ...")

    loop Refinement Loop (until quality >= min_rating or max_refinements reached)
        EvalOptWF->>Optimizer: generate("Rewrite this sentence: ... / Improve based on feedback: ...")
        Optimizer-->>EvalOptWF: Rewritten Sentence (Response)
        EvalOptWF->>EvalOptWF: Store current response

        EvalOptWF->>Evaluator: generate_structured("Evaluate this: ...", response_model=EvaluationResult)
        Evaluator-->>EvalOptWF: EvaluationResult (rating, feedback, needs_improvement)
        EvalOptWF->>EvalOptWF: Record evaluation

        alt Rating < min_rating AND needs_improvement = true
            EvalOptWF->>EvalOptWF: Prepare prompt for next iteration (with feedback)
        else
            EvalOptWF->>EvalOptWF: Break loop
        end
    end

    EvalOptWF->>User: Return Best Response Found
```

**Code Glance:**

Looking at `src/mcp_agent/workflows/evaluator_optimizer/evaluator_optimizer.py`, the `EvaluatorOptimizerLLM` class inherits from `AugmentedLLM`. Its `generate` method contains the core loop:

```python
# --- Simplified concept from: src/mcp_agent/workflows/evaluator_optimizer/evaluator_optimizer.py ---
class EvaluatorOptimizerLLM(AugmentedLLM[MessageParamT, MessageT]):
    # ... __init__ sets up self.optimizer_llm, self.evaluator_llm, etc. ...

    async def generate(
        self,
        message: str | MessageParamT | List[MessageParamT],
        request_params: RequestParams | None = None,
    ) -> List[MessageT]:
        refinement_count = 0
        response = None
        best_response = None
        best_rating = QualityRating.POOR
        current_message = message # Start with the original request

        while refinement_count < self.max_refinements:
            # 1. Call the Optimizer LLM
            # Use context manager for Agent lifecycle if optimizer is an Agent
            async with contextlib.AsyncExitStack() as stack:
                if isinstance(self.optimizer, Agent):
                    await stack.enter_async_context(self.optimizer)
                response = await self.optimizer_llm.generate(
                    message=current_message, # Pass original request or refinement prompt
                    request_params=request_params,
                )

            if not best_response or best_rating == QualityRating.POOR:
                 best_response = response # Keep first response

            # 2. Call the Evaluator LLM
            eval_prompt = self._build_eval_prompt(str(message), str(response), refinement_count)
            evaluation_result = None
            async with contextlib.AsyncExitStack() as stack:
                if isinstance(self.evaluator, Agent):
                    await stack.enter_async_context(self.evaluator)
                evaluation_result = await self.evaluator_llm.generate_structured(
                    message=eval_prompt,
                    response_model=EvaluationResult,
                    request_params=request_params,
                )

            # 3. Track best response
            if evaluation_result.rating.value > best_rating.value:
                best_rating = evaluation_result.rating
                best_response = response

            # 4. Check stopping conditions
            if (
                evaluation_result.rating.value >= self.min_rating.value
                or not evaluation_result.needs_improvement
            ):
                break # Quality met or no improvement needed

            # 5. Prepare for next iteration
            current_message = self._build_refinement_prompt(
                str(message), str(response), evaluation_result, refinement_count
            )
            refinement_count += 1

        return best_response # Return the best one found

    # ... helper methods _build_eval_prompt, _build_refinement_prompt ...
```

The key idea is that the workflow class acts as a coordinator, calling the underlying LLMs (attached to agents) in a specific sequence or pattern, managing state (like the current draft or plan), and deciding when the process is complete.

## Conclusion

You've learned about **Workflows** in `mcp-agent`, which are essential for tackling tasks more complex than a single agent interaction:

*   Workflows provide **high-level strategies** for coordinating multiple agents or LLM steps.
*   They encapsulate common patterns like **Routing**, **Orchestration**, **Parallel Execution**, **Refinement**, and **Swarm Collaboration**.
*   Using workflows simplifies the development of sophisticated multi-agent applications by handling the coordination logic.
*   Examples like `EvaluatorOptimizer` and `Router` show how workflows structure agent teamwork.

Workflows build upon the core concepts of Agents, AugmentedLLMs, Servers, Configuration, and MCPApp to enable the creation of truly powerful and flexible AI systems. This chapter concludes our introductory tour of the core concepts in `mcp-agent`. With these building blocks, you're now equipped to start building your own specialized AI agents and applications!

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)