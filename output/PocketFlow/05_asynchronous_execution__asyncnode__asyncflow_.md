# Chapter 5: Speedy Steps - Asynchronous Execution (AsyncNode, AsyncFlow)

In [Chapter 4: Making Choices - Conditional Transitions](04_conditional_transitions.md), we saw how to make our workflows follow different paths based on decisions made in our `Node`s. Our workflows are getting smarter!

But what about making them faster? Imagine you have a step in your workflow that needs to download a large file or wait for a response from a slow website (we call these I/O-bound tasks). In a standard synchronous workflow (like the ones we've built so far with `Node` and `Flow`), the entire process would just *stop* and wait during that download. Nothing else can happen until the download is finished.

It's like a chef making soup. If the recipe says "Boil water for 10 minutes," a strictly sequential chef would stand by the pot, watching it boil, unable to do anything else. But a smart chef knows they can start the water boiling (`await` the boiling task) and then immediately start chopping vegetables while the water heats up! This multitasking makes the whole cooking process much faster.

Python's `async` and `await` features allow us to write code that works like the smart chef. It lets a program start a long-waiting task (like boiling water or a network request) and then switch to doing other work while waiting, rather than just freezing. PocketFlow supports this with **`AsyncNode`** and **`AsyncFlow`**.

## The Problem: Waiting is Wasting Time

Let's consider a simple workflow:
1.  Fetch some data from a slow online source (takes 3 seconds).
2.  Process the data quickly.

If we use a regular `Node` for step 1, our program will be completely idle for those 3 seconds. If this workflow was part of a larger application (like a web server handling requests), that waiting time could block other requests from being handled.

## The Solution: `async` and `await`

Python's `asyncio` library helps us write *asynchronous* code. The key idea is:
*   Tasks that might involve waiting (like network I/O, disk I/O) are defined using `async def`.
*   When we call such an async function, we use the `await` keyword. This tells Python: "Start this task. If it has to wait, please pause *this specific task* and go do something else that's ready to run. Let me know when this task is done."

This allows a single program to juggle multiple waiting tasks efficiently without getting completely stuck on one.

## Meet `AsyncNode`: The Asynchronous Step

`AsyncNode` is the asynchronous version of the `Node` we learned about in [Chapter 1: Nodes - The Building Blocks of Your Workflow](01_node__basenode__node_.md) and [Chapter 2: Giving Steps a Second Chance - The Retry Mechanism (Node)](02_retry_mechanism__node_.md). It works very similarly, but with a key difference: its core methods are defined using `async def`.

Instead of `prep`, `exec`, and `post`, you implement:
*   `async def prep_async(self, shared)`
*   `async def exec_async(self, prep_res)`
*   `async def post_async(self, shared, prep_res, exec_res)`

If you need retries (like `Node`), `AsyncNode` also supports them automatically for `exec_async`, and you can optionally implement:
*   `async def exec_fallback_async(self, prep_res, exc)`

Let's create an `AsyncNode` that simulates fetching data slowly:

```python
import asyncio # Python's library for async operations
from pocketflow import AsyncNode 

shared_data = {}

class SlowFetchDataNode(AsyncNode):
    def __init__(self):
        # AsyncNode supports retries too!
        super().__init__(max_retries=2, wait=0.5) 

    async def prep_async(self, shared):
        print("FetchData: Preparing to fetch...")
        # Maybe get URL from shared data or config
        return "http://slow-service.com/data"

    async def exec_async(self, prep_res):
        url = prep_res
        print(f"FetchData: Fetching from {url} (will take 3s)...")
        # Simulate a slow network call using asyncio.sleep
        await asyncio.sleep(3) 
        print("FetchData: ...Data fetched!")
        # In real code, use an async library like aiohttp here
        return {"user_id": 123, "value": "PocketFlow rocks!"}

    async def post_async(self, shared, prep_res, exec_res):
        print("FetchData: Storing fetched data in shared.")
        shared['fetched_data'] = exec_res
        # Return an action string if needed for conditional transitions
        return "success" 
```

**Explanation:**

1.  We import `asyncio` and `AsyncNode`.
2.  We inherit from `AsyncNode`.
3.  We define `prep_async`, `exec_async`, and `post_async` using `async def`.
4.  Inside `exec_async`, we use `await asyncio.sleep(3)` to simulate a 3-second wait *without blocking* the entire program. This `await` signals that Python's event loop can switch to other tasks if any are ready.
5.  We still call `super().__init__()` to potentially configure retries, just like with `Node`. `AsyncNode` handles retries asynchronously.

**Important Note:** You cannot mix and match! If you inherit from `AsyncNode`, you *must* use the `_async` versions of the methods (`prep_async`, etc.). Trying to use the regular `prep`, `exec`, `post` in an `AsyncNode` will raise an error.

## Meet `AsyncFlow`: The Asynchronous Orchestrator

Just like we needed a `Flow` to run connected `Node`s, we need an **`AsyncFlow`** to run workflows that contain `AsyncNode`s.

`AsyncFlow` works very similarly to the `Flow` from [Chapter 3: Connecting the Dots - Orchestrating Steps with Flow](03_flow__flow_.md), but it's designed to handle the `async`/`await` nature of `AsyncNode`s.

Key differences:
1.  You create it just like a `Flow`: `my_async_flow = AsyncFlow(start=first_node)`
2.  To run it, you *must* use `await my_async_flow.run_async(shared_data)`

`AsyncFlow` is quite flexible – it can orchestrate a mix of regular `Node`s and `AsyncNode`s within the same workflow!

## Building an Asynchronous Workflow

Let's combine our `SlowFetchDataNode` with a regular `Node` that processes the data:

**1. Define the Nodes:**

```python
# (AsyncNode: SlowFetchDataNode from above)

# Regular Node for processing
from pocketflow import Node 

class ProcessDataNode(Node): # Regular synchronous Node
    def prep(self, shared):
        print("ProcessData: Getting data from shared.")
        # Retrieve data fetched by the previous async node
        return shared.get('fetched_data', {}) 

    def exec(self, prep_res):
        data = prep_res
        print(f"ProcessData: Processing data {data}...")
        # Perform some quick processing
        processed_info = f"Processed User ID: {data.get('user_id')}"
        return processed_info

    def post(self, shared, prep_res, exec_res):
        print(f"ProcessData: Storing result '{exec_res}'.")
        shared['processed_result'] = exec_res
```

**2. Create Instances and Define Transitions:**

```python
from pocketflow import AsyncFlow # Import AsyncFlow

# Create instances
fetch_step = SlowFetchDataNode()
process_step = ProcessDataNode()

# Connect them using conditional transition from Chapter 4
fetch_step - "success" >> process_step 

# Create the AsyncFlow
data_pipeline = AsyncFlow(start=fetch_step) 
```

**Explanation:**

1.  We have one `AsyncNode` (`fetch_step`) and one regular `Node` (`process_step`).
2.  We connect them just like before. `AsyncFlow` knows how to handle both types. `fetch_step` returns `"success"` from its `post_async`, so we use `fetch_step - "success" >> process_step`.
3.  We create an `AsyncFlow`, specifying `fetch_step` as the start.

**3. Run the AsyncFlow:**

To run code using `async`/`await`, you typically need an "event loop runner." The simplest way is `asyncio.run()`.

```python
import asyncio

async def main():
    print("--- Running Async Data Pipeline ---")
    shared_data = {} # Start with empty shared data
    # Run the AsyncFlow using await and run_async()
    await data_pipeline.run_async(shared_data) 
    print("--- Async Data Pipeline Finished ---")
    print(f"Final shared data: {shared_data}")

# Use asyncio.run() to execute the main async function
if __name__ == "__main__":
    asyncio.run(main()) 
```

**Explanation:**

1.  We define an `async def main()` function because `await` can only be used inside an `async` function.
2.  Inside `main`, we call `await data_pipeline.run_async(shared_data)`. This starts the flow.
3.  `asyncio.run(main())` starts the Python event loop and executes our `main` function.

**Expected Output:**

```text
--- Running Async Data Pipeline ---
FetchData: Preparing to fetch...
FetchData: Fetching from http://slow-service.com/data (will take 3s)...
# <--- Program waits here for 3 seconds, BUT is not blocked --->
# <--- Other asyncio tasks COULD run here if they existed --->
FetchData: ...Data fetched!
FetchData: Storing fetched data in shared.
ProcessData: Getting data from shared.
ProcessData: Processing data {'user_id': 123, 'value': 'PocketFlow rocks!'}...
ProcessData: Storing result 'Processed User ID: 123'.
--- Async Data Pipeline Finished ---
Final shared data: {'fetched_data': {'user_id': 123, 'value': 'PocketFlow rocks!'}, 'processed_result': 'Processed User ID: 123'}
```

The key benefit here is that during the `await asyncio.sleep(3)` in `SlowFetchDataNode`, the Python event loop was free to handle other asynchronous tasks if there were any waiting. The entire application didn't freeze.

## How It Works Internally: Async/Await Orchestration

The core idea is that `async def` functions, when `await`ed, can yield control back to the event loop if they encounter a waiting operation (like `asyncio.sleep` or actual I/O).

**1. `AsyncNode` Execution:**

When an `AsyncFlow` runs an `AsyncNode`, it calls the node's `_run_async` method.

```python
# Simplified from pocketflow/__init__.py (AsyncNode)
async def _run_async(self, shared):
    # 1. Await prep_async
    p = await self.prep_async(shared) 
    # 2. Await _exec (which handles retries and awaits exec_async/fallback_async)
    e = await self._exec(p)      
    # 3. Await post_async and return its result
    return await self.post_async(shared, p, e) 

async def _exec(self, prep_res): # Internal method handling retries
    for i in range(self.max_retries):
        try:
            # Await the user's exec_async
            return await self.exec_async(prep_res) 
        except Exception as e:
            if i == self.max_retries - 1:
                # Await the user's fallback_async on last retry
                return await self.exec_fallback_async(prep_res, e) 
            if self.wait > 0:
                # Use async sleep for waiting between retries
                await asyncio.sleep(self.wait) 
```

Each `await` is a point where the node might pause and let other async tasks run.

**2. `AsyncFlow` Orchestration:**

The `AsyncFlow`'s internal orchestrator (`_orch_async`) checks if the current node is an `AsyncNode`. If yes, it uses `await` and the node's `_run_async`; otherwise, it calls the regular `_run` for synchronous nodes.

```mermaid
sequenceDiagram
    participant Runner as asyncio.run()
    participant AFlow as AsyncFlow (data_pipeline)
    participant FetchNode as AsyncNode (fetch_step)
    participant ProcNode as Node (process_step)
    participant Shared as shared_data

    Runner->>AFlow: await run_async(Shared)
    activate AFlow
    AFlow->>AFlow: await _run_async(Shared)
    AFlow->>AFlow: await _orch_async(Shared) # Start orchestration
    Note over AFlow: Current Node = FetchNode
    AFlow->>FetchNode: await _run_async(Shared) # It's an AsyncNode
    activate FetchNode
    Note over FetchNode: await prep_async()...
    Note over FetchNode: await exec_async() -> await asyncio.sleep(3)
    Note over FetchNode: ---> Yields control back for 3s <---
    Note over FetchNode: ... sleep finishes ...
    Note over FetchNode: await post_async() -> returns "success"
    FetchNode-->>AFlow: Return action="success"
    deactivate FetchNode
    AFlow->>AFlow: get_next_node(FetchNode, "success")
    Note over AFlow: Found ProcNode as next
    AFlow->>ProcNode: _run(Shared) # It's a regular Node
    activate ProcNode
    Note over ProcNode: Runs prep(), exec(), post() synchronously
    ProcNode-->>AFlow: Return action=None ("default")
    deactivate ProcNode
    AFlow->>AFlow: get_next_node(ProcNode, None)
    Note over AFlow: No successor found, Flow ends.
    AFlow-->>Runner: Return final result
    deactivate AFlow
```

**Code Reference (`AsyncFlow._orch_async`):**

```python
# Simplified from pocketflow/__init__.py (AsyncFlow)
async def _orch_async(self, shared, params=None):
    curr, p = copy.copy(self.start), (params or {**self.params})
    while curr:
        curr.set_params(p)
        
        # *** Run the current node (check if Async or Sync) ***
        if isinstance(curr, AsyncNode):
            # Use await and _run_async for AsyncNode
            action = await curr._run_async(shared) 
        else:
            # Use regular _run for Node/BaseNode
            action = curr._run(shared) 
            
        # *** Find the next node (same logic as Flow) ***
        curr = copy.copy(self.get_next_node(curr, action)) 
```

The orchestrator seamlessly handles both synchronous and asynchronous nodes within the same flow.

## Conclusion

You've learned how to incorporate **asynchronous operations** into your PocketFlow workflows using `AsyncNode` and `AsyncFlow`.

*   Use `AsyncNode` for steps that involve waiting for I/O (like network requests, database calls, or file operations). Define its logic using `async def` methods (`prep_async`, `exec_async`, `post_async`).
*   Use `AsyncFlow` to orchestrate workflows containing `AsyncNode`s (or a mix of async and sync nodes).
*   Run your `AsyncFlow` using `await flow.run_async(shared_data)`.
*   This allows your workflow to efficiently handle waiting periods without blocking the entire application, making it more responsive, especially for I/O-bound tasks.

While `AsyncFlow` allows individual nodes to be non-blocking, it still runs the nodes *sequentially* based on the defined transitions. What if you have a *batch* of items, and you want to process them all, potentially in parallel? That's where Batch Processing comes in!

**Next Up:** [Chapter 6: Batch Processing (BatchNode, BatchFlow, AsyncBatchNode, AsyncParallelBatchNode, AsyncBatchFlow, AsyncParallelBatchFlow)](06_batch_processing__batchnode__batchflow__asyncbatchnode__asyncparallelbatchnode__asyncbatchflow__asyncparallelbatchflow_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)