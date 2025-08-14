# Chapter 6: Handling Many Items at Once - Batch Processing

Welcome to the final chapter in our introductory PocketFlow series! In [Chapter 5: Speedy Steps - Asynchronous Execution (AsyncNode, AsyncFlow)](05_asynchronous_execution__asyncnode__asyncflow_.md), we learned how to make individual steps in our workflow faster, especially when waiting for things like network requests, using `AsyncNode` and `AsyncFlow`.

But what if the challenge isn't just one slow step, but rather that we need to perform the *same* task or workflow on *many* different items?

Imagine you have a big list of customer emails, and you want to send a personalized welcome message to each one. Or maybe you have hundreds of image files that all need to be resized. Doing these one by one manually is tedious, and even running a simple `Flow` for each item sequentially might be inefficient.

This is where **Batch Processing** comes in! It's like having a super-efficient recipe designed specifically for making a large batch of cookies. Instead of making one cookie at a time, you prepare the dough (`prep`), then you process multiple trays (items) either one after another or even several trays at the same time using multiple ovens (parallel processing)!

PocketFlow provides several tools for handling batches:
*   **`BatchNode`**: Applies a Node's logic to each item in a list.
*   **`BatchFlow`**: Runs an entire Flow for each item in a list.
*   **Asynchronous Versions**: `AsyncBatchNode`, `AsyncParallelBatchNode`, `AsyncBatchFlow`, `AsyncParallelBatchFlow` allow for doing batch work asynchronously, either one item after the other (but non-blocking) or many items truly in parallel!

Let's dive in!

## `BatchNode`: Processing Items Within a Single Step

Sometimes, you just need one specific step in your workflow to operate on a list of items. For example, maybe you fetch a list of product IDs, and the *next step* needs to convert all those IDs into product names.

`BatchNode` is perfect for this. It inherits from `Node` (so it has retries!), but its `_exec` method is designed differently:

1.  Your `prep` method should return a list of items (e.g., `[item1, item2, item3]`).
2.  `BatchNode` will automatically call your *regular* `exec` method **once for each item** in the list returned by `prep`.
3.  The `_exec` method of `BatchNode` collects the results from each individual `exec` call into a new list.
4.  This list of results is then passed to your `post` method as `exec_res`.

**Example: Capitalizing a List of Names**

Let's create a `BatchNode` that takes a list of names from `shared` data and returns a list of capitalized names.

```python
from pocketflow import BatchNode 

shared_data = {'names': ['alice', 'bob', 'charlie']}

class CapitalizeNamesNode(BatchNode):
    def prep(self, shared):
        print("Prep: Getting list of names...")
        # Return the list of items to be processed
        return shared.get('names', []) 

    def exec(self, name_item): # Receives ONE item at a time
        print(f"  Exec: Capitalizing '{name_item}'...")
        # Process a single item
        return name_item.capitalize() 

    def post(self, shared, prep_res, exec_res):
        # prep_res is the original list ['alice', 'bob', 'charlie']
        # exec_res is the list of results ['Alice', 'Bob', 'Charlie']
        print(f"Post: Got capitalized names: {exec_res}")
        shared['capitalized_names'] = exec_res

# Create and run the node
capitalize_step = CapitalizeNamesNode()
print("--- Running CapitalizeNamesNode ---")
capitalize_step.run(shared_data) 
print("--- Finished ---")
print(f"Shared data now: {shared_data}")
```

**Explanation:**

1.  We inherit from `BatchNode`.
2.  `prep` returns the list `['alice', 'bob', 'charlie']`.
3.  `BatchNode` internally loops through this list.
4.  It calls our `exec` method three times: once with `"alice"`, once with `"bob"`, and once with `"charlie"`.
5.  Our `exec` method capitalizes the single name it receives.
6.  `BatchNode` collects the results: `['Alice', 'Bob', 'Charlie']`.
7.  This list of results is passed to `post` as `exec_res`.

**Expected Output:**

```text
--- Running CapitalizeNamesNode ---
Prep: Getting list of names...
  Exec: Capitalizing 'alice'...
  Exec: Capitalizing 'bob'...
  Exec: Capitalizing 'charlie'...
Post: Got capitalized names: ['Alice', 'Bob', 'Charlie']
--- Finished ---
Shared data now: {'names': ['alice', 'bob', 'charlie'], 'capitalized_names': ['Alice', 'Bob', 'Charlie']}
```

Notice how `exec` was called for each item!

**Internal Look (`BatchNode._exec`):**

The magic is simple. `BatchNode` overrides the `_exec` method it inherits from `Node`.

```python
# Simplified from pocketflow/__init__.py
class BatchNode(Node):
    def _exec(self, items): # 'items' is the list from prep
        # Uses a list comprehension to call the PARENT's _exec 
        # (which handles retries and calls your actual exec) for each item.
        return [super(BatchNode, self)._exec(i) for i in (items or [])] 
```

It just iterates through the `items` list and calls the standard single-item execution logic (`super(BatchNode, self)._exec`) for each one, collecting the results.

## `BatchFlow`: Running a Whole Workflow Per Item

`BatchNode` is great for applying one step's logic to many items. But what if you want to run your *entire multi-step flow* for each item in a list? For instance, for each email address, you might want to: 1. Look up user details, 2. Generate a custom message, 3. Send the email.

This is where `BatchFlow` comes in. It inherits from `Flow` but behaves differently:

1.  Its `prep` method should return a list of items. Each "item" here is often a *dictionary* containing parameters specific to one run of the flow (e.g., `[{'email': 'a@a.com'}, {'email': 'b@b.com'}]`).
2.  `BatchFlow` will then run the *entire sequence of nodes* defined in the flow (starting from `self.start`), **once for each item** dictionary returned by `prep`.
3.  Crucially, for each run, it merges the item's dictionary with the flow's parameters, making the item-specific data available to the nodes within that specific run.

**Example: Personalized Greetings Flow for a List**

Let's adapt the greeting flow from [Chapter 3: Flow (Flow)](03_flow__flow_.md) to use `BatchFlow` to greet multiple people.

```python
from pocketflow import Node, BatchFlow 

# Node 1: Gets the name for this specific run
class GetNameForRun(Node):
    def exec(self, prep_res):
        # 'self.params' gets updated by BatchFlow for each item!
        name = self.params.get('user_name', 'Guest') 
        print(f"  GetName: Found name '{name}' for this run.")
        return name

# Node 2: Greets the specific name
class GreetSpecificUser(Node):
    def exec(self, name): # Receives name from GetNameForRun.post
        greeting = f"Hello, {name}!"
        print(f"  GreetUser: {greeting}")
        # In a real flow, we might store results in shared data
        return greeting # Result for this one flow run

# Define the Nodes and Flow Structure
get_name = GetNameForRun()
greet_user = GreetSpecificUser()
get_name >> greet_user # Simple linear flow

# Create the BatchFlow
class MultiGreetingFlow(BatchFlow):
    def prep(self, shared):
        print("Prep (BatchFlow): Preparing list of people to greet.")
        # Each dict is an "item" for one flow run
        items = [
            {'user_name': 'Alice'}, 
            {'user_name': 'Bob'},
            {'user_name': 'Charlie', 'extra_param': 'value'} # Can have extra data
        ]
        return items # Return the list of parameter dicts

    def post(self, shared, prep_res, exec_res):
        # prep_res is the list of items returned by prep
        # exec_res is None because BatchFlow's _orch doesn't return results list
        print("Post (BatchFlow): Finished processing all items.")

# Instantiate and run the BatchFlow
multi_greet_flow = MultiGreetingFlow(start=get_name)
shared_data = {}
print("--- Running MultiGreetingFlow ---")
multi_greet_flow.run(shared_data)
print("--- Finished ---")
```

**Explanation:**

1.  We define two simple nodes. `GetNameForRun` now reads the name from `self.params`, which `BatchFlow` will populate.
2.  We create `MultiGreetingFlow` inheriting from `BatchFlow`.
3.  Its `prep` method returns a list of dictionaries. Each dictionary represents the parameters for one execution of the `get_name >> greet_user` sequence.
4.  When `multi_greet_flow.run()` is called:
    *   The `prep` method runs, returning the list of 3 dictionaries.
    *   `BatchFlow` loops through this list.
    *   **Run 1:** It runs the `get_name >> greet_user` flow with `self.params` temporarily updated with `{'user_name': 'Alice'}`.
    *   **Run 2:** It runs the `get_name >> greet_user` flow with `self.params` temporarily updated with `{'user_name': 'Bob'}`.
    *   **Run 3:** It runs the `get_name >> greet_user` flow with `self.params` temporarily updated with `{'user_name': 'Charlie', 'extra_param': 'value'}`.
    *   Finally, the `post` method of `MultiGreetingFlow` runs.

**Expected Output:**

```text
--- Running MultiGreetingFlow ---
Prep (BatchFlow): Preparing list of people to greet.
  GetName: Found name 'Alice' for this run.
  GreetUser: Hello, Alice!
  GetName: Found name 'Bob' for this run.
  GreetUser: Hello, Bob!
  GetName: Found name 'Charlie' for this run.
  GreetUser: Hello, Charlie!
Post (BatchFlow): Finished processing all items.
--- Finished ---
```

Notice how the entire two-step flow executed three times, once for each person!

**Internal Look (`BatchFlow._run`):**

`BatchFlow` overrides the `_run` method from `Flow`.

```python
# Simplified from pocketflow/__init__.py
class BatchFlow(Flow):
    def _run(self, shared):
        # 1. Run this BatchFlow's own prep method
        batch_params_list = self.prep(shared) or [] 
        # 2. Loop through the list returned by prep
        for item_params in batch_params_list: 
            # 3. For each item, call the Flow's orchestrator (_orch)
            #    passing the item's params merged with existing params.
            self._orch(shared, {**self.params, **item_params}) 
        # 4. Run this BatchFlow's own post method
        return self.post(shared, batch_params_list, None) 
```

It gets the list of parameter dictionaries from `prep`, then loops through them, calling the standard flow orchestration logic (`self._orch`) for each one with the appropriate parameters.

## Going Faster: Asynchronous Batch Processing

The standard `BatchNode` and `BatchFlow` process items one after another (sequentially). If the processing for each item involves waiting (like our cookie analogy - waiting for one tray to bake before starting the next), this can be slow.

Just like we used `AsyncNode` and `AsyncFlow` in [Chapter 5](05_asynchronous_execution__asyncnode__asyncflow_.md) to handle waiting without blocking, we can use asynchronous batch classes to speed things up, especially for I/O-bound tasks per item.

There are two main flavors:
1.  **Sequential Async:** Process items one by one, but `await` each step so the event loop isn't blocked (like using one oven, but doing other chores while it bakes).
2.  **Parallel Async:** Start processing *multiple* items concurrently using `asyncio.gather` (like using multiple ovens at the same time).

Let's look at the asynchronous versions of `BatchNode` and `BatchFlow`.

### `AsyncBatchNode` vs. `AsyncParallelBatchNode`

These apply an `async def exec_async` method to each item in a list returned by `async def prep_async`.

*   **`AsyncBatchNode` (Sequential Async):** Executes `await self.exec_async(item)` for each item one after the other. Good if the order matters or if you don't want to overload a resource.
*   **`AsyncParallelBatchNode` (Parallel Async):** Executes `await asyncio.gather(...)` on all the `exec_async(item)` calls. This runs them concurrently, which is much faster if `exec_async` involves waiting (like network requests).

**Example: Fetching Multiple URLs**

Imagine `exec_async` fetches data from a URL and takes 1 second per URL.

```python
import asyncio
from pocketflow import AsyncBatchNode, AsyncParallelBatchNode

# Base class for fetching simulation
class BaseFetchNode:
    async def prep_async(self, shared):
        return shared.get('urls', [])
    
    async def exec_async(self, url_item): # The async logic per item
        print(f"  Exec: Starting fetch for {url_item}...")
        await asyncio.sleep(1) # Simulate 1s network delay
        print(f"  Exec: ...Finished fetch for {url_item}")
        return f"Data from {url_item}"

    async def post_async(self, shared, prep_res, exec_res):
        print(f"Post: Got results: {exec_res}")
        shared['fetch_results'] = exec_res

# --- Sequential Async Batch ---
class SequentialFetchNode(AsyncBatchNode, BaseFetchNode): pass 

# --- Parallel Async Batch ---
class ParallelFetchNode(AsyncParallelBatchNode, BaseFetchNode): pass 

async def main():
    urls = ["url1", "url2", "url3"]
    
    print("--- Running Sequential AsyncBatchNode ---")
    seq_node = SequentialFetchNode()
    shared_seq = {'urls': urls}
    start_time = asyncio.get_event_loop().time()
    await seq_node.run_async(shared_seq)
    duration = asyncio.get_event_loop().time() - start_time
    print(f"Sequential Duration: {duration:.2f}s\n") # Expect ~3s

    print("--- Running Parallel AsyncParallelBatchNode ---")
    par_node = ParallelFetchNode()
    shared_par = {'urls': urls}
    start_time = asyncio.get_event_loop().time()
    await par_node.run_async(shared_par)
    duration = asyncio.get_event_loop().time() - start_time
    print(f"Parallel Duration: {duration:.2f}s") # Expect ~1s

if __name__ == "__main__": asyncio.run(main())
```

**Explanation:**

1.  We define the common logic in `BaseFetchNode` with `prep_async` and `exec_async`.
2.  `SequentialFetchNode` inherits from `AsyncBatchNode`.
3.  `ParallelFetchNode` inherits from `AsyncParallelBatchNode`.
4.  We run both, timing them.

**Expected Output:**

```text
--- Running Sequential AsyncBatchNode ---
  Exec: Starting fetch for url1...
  Exec: ...Finished fetch for url1
  Exec: Starting fetch for url2...
  Exec: ...Finished fetch for url2
  Exec: Starting fetch for url3...
  Exec: ...Finished fetch for url3
Post: Got results: ['Data from url1', 'Data from url2', 'Data from url3']
Sequential Duration: 3.00s  # Approx 3 seconds

--- Running Parallel AsyncParallelBatchNode ---
  Exec: Starting fetch for url1...
  Exec: Starting fetch for url2...
  Exec: Starting fetch for url3...
  Exec: ...Finished fetch for url1
  Exec: ...Finished fetch for url2
  Exec: ...Finished fetch for url3
Post: Got results: ['Data from url1', 'Data from url2', 'Data from url3']
Parallel Duration: 1.00s # Approx 1 second
```

As expected, the parallel version is much faster because the 1-second waits happened concurrently!

**Internal Look (`_exec` methods):**

```python
# Simplified from pocketflow/__init__.py

class AsyncBatchNode(AsyncNode, BatchNode):
    async def _exec(self, items): 
        # Await each item's execution sequentially
        return [await super(AsyncBatchNode, self)._exec(i) for i in items] 

class AsyncParallelBatchNode(AsyncNode, BatchNode):
    async def _exec(self, items): 
        # Use asyncio.gather to run all item executions concurrently
        return await asyncio.gather(*(super(AsyncParallelBatchNode, self)._exec(i) for i in items)) 
```

The key difference is the `asyncio.gather` used by `AsyncParallelBatchNode`.

### `AsyncBatchFlow` vs. `AsyncParallelBatchFlow`

These run an entire asynchronous flow (potentially containing `AsyncNode`s) for each item generated by `async def prep_async`.

*   **`AsyncBatchFlow` (Sequential Async Flow Runs):** Executes `await self._orch_async(...)` for each item's parameters, one flow run after the other.
*   **`AsyncParallelBatchFlow` (Parallel Async Flow Runs):** Executes `await asyncio.gather(...)` on all the `_orch_async(...)` calls for each item. This runs the *entire flow* for multiple items concurrently. This is extremely powerful for independent, I/O-heavy workflows.

**Example: Running a Slow Multi-Step Process Concurrently**

Imagine a 2-step flow where each step takes 0.5s (total 1s per flow run).

```python
import asyncio
from pocketflow import AsyncNode, AsyncBatchFlow, AsyncParallelBatchFlow

# --- Define Nodes for the sub-flow ---
class StepA(AsyncNode):
    async def exec_async(self, prep_res):
        item_id = self.params.get('id')
        print(f"  Item {item_id}: Running Step A...")
        await asyncio.sleep(0.5)
        return f"A_done_{item_id}"
class StepB(AsyncNode):
    async def exec_async(self, res_from_A):
        item_id = self.params.get('id')
        print(f"  Item {item_id}: Running Step B...")
        await asyncio.sleep(0.5)
        return f"B_done_{item_id} (from {res_from_A})"

# --- Define Base Batch Flow ---
class BaseMultiStepFlow:
    async def prep_async(self, shared):
        return [{'id': 1}, {'id': 2}, {'id': 3}] # Items to process
    async def post_async(self, shared, prep_res, exec_res):
        print(f"Post (BatchFlow): Finished all items.")

# --- Sequential Flow Runner ---
class SequentialMultiStep(AsyncBatchFlow, BaseMultiStepFlow): pass

# --- Parallel Flow Runner ---
class ParallelMultiStep(AsyncParallelBatchFlow, BaseMultiStepFlow): pass

async def main():
    # Connect nodes for the sub-flow
    step_a, step_b = StepA(), StepB()
    step_a >> step_b
    
    print("--- Running Sequential AsyncBatchFlow ---")
    seq_flow = SequentialMultiStep(start=step_a)
    start_time = asyncio.get_event_loop().time()
    await seq_flow.run_async({})
    duration = asyncio.get_event_loop().time() - start_time
    print(f"Sequential Duration: {duration:.2f}s\n") # Expect ~3s

    print("--- Running Parallel AsyncParallelBatchFlow ---")
    par_flow = ParallelMultiStep(start=step_a)
    start_time = asyncio.get_event_loop().time()
    await par_flow.run_async({})
    duration = asyncio.get_event_loop().time() - start_time
    print(f"Parallel Duration: {duration:.2f}s") # Expect ~1s

if __name__ == "__main__": asyncio.run(main())
```

**Explanation:**

1.  We define two async steps, `StepA` and `StepB`, each taking 0.5s.
2.  We define base `prep_async` and `post_async` in `BaseMultiStepFlow`.
3.  `SequentialMultiStep` inherits `AsyncBatchFlow`.
4.  `ParallelMultiStep` inherits `AsyncParallelBatchFlow`.
5.  We run both, timing them.

**Expected Output:**

```text
--- Running Sequential AsyncBatchFlow ---
  Item 1: Running Step A...
  Item 1: Running Step B...
  Item 2: Running Step A...
  Item 2: Running Step B...
  Item 3: Running Step A...
  Item 3: Running Step B...
Post (BatchFlow): Finished all items.
Sequential Duration: 3.00s # Approx 3s (3 items * 1s/item)

--- Running Parallel AsyncParallelBatchFlow ---
  Item 1: Running Step A...
  Item 2: Running Step A...
  Item 3: Running Step A...
  Item 1: Running Step B...
  Item 2: Running Step B...
  Item 3: Running Step B...
Post (BatchFlow): Finished all items.
Parallel Duration: 1.00s # Approx 1s (longest path)
```

Again, the parallel version (`AsyncParallelBatchFlow`) significantly speeds up the total time by running the entire 1-second flow for all three items concurrently.

**Internal Look (`_run_async` methods):**

```python
# Simplified from pocketflow/__init__.py

class AsyncBatchFlow(AsyncFlow, BatchFlow):
    async def _run_async(self, shared):
        pr = await self.prep_async(shared) or []
        # Loop and await each flow orchestration sequentially
        for bp in pr: 
            await self._orch_async(shared, {**self.params, **bp}) 
        return await self.post_async(shared, pr, None)

class AsyncParallelBatchFlow(AsyncFlow, BatchFlow):
    async def _run_async(self, shared):
        pr = await self.prep_async(shared) or []
        # Use asyncio.gather to run all flow orchestrations concurrently
        await asyncio.gather(*(self._orch_async(shared, {**self.params, **bp}) for bp in pr)) 
        return await self.post_async(shared, pr, None)
```

Once more, `asyncio.gather` is the key ingredient for the parallel version, this time applied to the entire flow orchestration (`self._orch_async`) for each item.

## Sequential vs Parallel Batch Visualization

Here's a simple way to think about the difference for asynchronous batch processing:

```mermaid
sequenceDiagram
    participant User
    participant SequentialBatch as Seq. Batch (Node/Flow)
    participant ParallelBatch as Par. Batch (Node/Flow)
    participant Item1 as Process Item 1
    participant Item2 as Process Item 2
    participant Item3 as Process Item 3

    User->>SequentialBatch: Start Processing [1, 2, 3]
    activate SequentialBatch
    SequentialBatch->>Item1: Start Process(1)
    activate Item1
    Note over SequentialBatch, Item1: Waits for Item 1 to finish...
    Item1-->>SequentialBatch: Done(1)
    deactivate Item1
    SequentialBatch->>Item2: Start Process(2)
    activate Item2
    Note over SequentialBatch, Item2: Waits for Item 2 to finish...
    Item2-->>SequentialBatch: Done(2)
    deactivate Item2
    SequentialBatch->>Item3: Start Process(3)
    activate Item3
    Note over SequentialBatch, Item3: Waits for Item 3 to finish...
    Item3-->>SequentialBatch: Done(3)
    deactivate Item3
    SequentialBatch-->>User: All Done
    deactivate SequentialBatch

    User->>ParallelBatch: Start Processing [1, 2, 3]
    activate ParallelBatch
    Note over ParallelBatch: Starts all items concurrently
    ParallelBatch->>Item1: Start Process(1)
    activate Item1
    ParallelBatch->>Item2: Start Process(2)
    activate Item2
    ParallelBatch->>Item3: Start Process(3)
    activate Item3
    Note over ParallelBatch, Item3: Waits for ALL items to finish...
    Item1-->>ParallelBatch: Done(1)
    deactivate Item1
    Item2-->>ParallelBatch: Done(2)
    deactivate Item2
    Item3-->>ParallelBatch: Done(3)
    deactivate Item3
    ParallelBatch-->>User: All Done
    deactivate ParallelBatch

```

## Conclusion

You've reached the end of our beginner's guide to PocketFlow! In this chapter, we explored the powerful **Batch Processing** capabilities:

*   **`BatchNode`**: Applies `exec` logic to each item in a list, sequentially.
*   **`BatchFlow`**: Runs an entire flow sequentially for each parameter set in a list from `prep`.
*   **`AsyncBatchNode`**: Runs `exec_async` sequentially (but non-blocking) for each item.
*   **`AsyncParallelBatchNode`**: Runs `exec_async` concurrently for all items using `asyncio.gather`. Much faster for I/O-bound `exec_async`.
*   **`AsyncBatchFlow`**: Runs an entire async flow sequentially (but non-blocking) for each item.
*   **`AsyncParallelBatchFlow`**: Runs an entire async flow concurrently for all items using `asyncio.gather`. Ideal for independent, I/O-heavy workflows per item.

By choosing the right batch tool, you can efficiently process large amounts of data or execute workflows for many different inputs, taking advantage of asynchronous and parallel execution to significantly speed up your tasks.

We hope these chapters have given you a solid foundation for building your own automated workflows with PocketFlow. Happy automating!

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)