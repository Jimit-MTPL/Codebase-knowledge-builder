# Chapter 1: Nodes - The Building Blocks of Your Workflow

Welcome to PocketFlow! We're excited to help you build powerful automated workflows.

Imagine you have a task you do often, like checking a website for updates, grabbing some information, and then sending yourself an email summary. Doing this manually is repetitive. PocketFlow helps you automate such processes, which we call "workflows".

But how do we represent each individual step in that process, like "checking the website" or "sending the email"? That's where **Nodes** come in!

Think of a workflow like a recipe. A recipe has distinct steps: "Preheat oven," "Chop vegetables," "Mix ingredients," etc. In PocketFlow, each of these steps is a **Node**. It's the most basic, fundamental unit of work in your workflow.

## Meet `BaseNode`: The Simplest Step

The simplest type of node is called `BaseNode`. It's like the basic template for any step in your workflow. To define what a specific step does, you create your own class that inherits from `BaseNode` and fill in three special methods:

1.  `prep(self, shared)`: **Prepare** for the task. This runs first. Use it to set things up, like getting configuration details or finding the right file path. Think of it as gathering your ingredients before cooking. The `shared` argument is a dictionary that can be used to share data between different nodes (we'll see more on this later).
2.  `exec(self, prep_res)`: **Execute** the main task. This is where the core work happens, like downloading the file, processing data, or calling an API. It receives any result returned by the `prep` method (`prep_res`). This is like the actual "chopping the vegetables" part.
3.  `post(self, shared, prep_res, exec_res)`: **Post-process** or clean up. This runs last. You can use it to format results, save data, or perform any cleanup actions. It receives the `shared` dictionary again, the result from `prep` (`prep_res`), and the result from `exec` (`exec_res`). This is like putting the chopped vegetables into a bowl.

Let's create a very simple `BaseNode` that just prints messages:

```python
from pocketflow import BaseNode

# A dictionary to share data (can start empty)
shared_data = {} 

class GreetingNode(BaseNode):
    def prep(self, shared):
        print("Preparation: Getting ready to greet...")
        name = "World" # Let's decide who to greet
        return name # Pass the name to exec

    def exec(self, prep_res):
        print("Execution: Generating the greeting...")
        # prep_res holds the name returned by prep
        greeting = f"Hello, {prep_res}!" 
        return greeting # Pass the greeting to post
        
    def post(self, shared, prep_res, exec_res):
        print("Post-processing: Displaying the greeting!")
        # exec_res holds the greeting returned by exec
        print(f" ---> {exec_res} <---")
        # We could also store things in shared_data here if needed
        # shared['last_greeting'] = exec_res 

# Create an instance of our node
greet_step = GreetingNode()

# Run the node!
print("Running the GreetingNode:")
greet_step.run(shared_data) 
print("GreetingNode finished.")
```

**Explanation:**

1.  We import `BaseNode` from `pocketflow`.
2.  We create a simple dictionary `shared_data` which could be used to pass information *between* different nodes if we had more than one.
3.  We define `GreetingNode`, inheriting from `BaseNode`.
4.  We implement `prep`, `exec`, and `post`, each printing a message and returning a value to the next step.
5.  We create an instance `greet_step = GreetingNode()`.
6.  We call `greet_step.run(shared_data)`. This executes the `prep`, `exec`, and `post` methods in order.

**Expected Output:**

```text
Running the GreetingNode:
Preparation: Getting ready to greet...
Execution: Generating the greeting...
Post-processing: Displaying the greeting!
 ---> Hello, World! <---
GreetingNode finished.
```

*(Note: You might see a warning like "Node won't run successors. Use Flow." when running a single node like this. Don't worry about it for now! It's just reminding you that nodes themselves don't automatically run the *next* step in a sequence. We'll learn how to chain nodes together using [Flow](03_flow__flow_.md) in Chapter 3.)*

## How a `BaseNode` Runs: Under the Hood

When you call `.run(shared_data)` on your `BaseNode`, PocketFlow orchestrates the execution of your `prep`, `exec`, and `post` methods. Here's a simplified view of what happens:

```mermaid
sequenceDiagram
    participant User
    participant YourNode as YourNode (BaseNode)
    participant SharedData as shared dict

    User->>YourNode: run(shared)
    activate YourNode
    YourNode->>YourNode: _run(shared)
    YourNode->>YourNode: prep(shared)
    Note right of YourNode: Your prep logic runs
    YourNode-->>SharedData: Access/Modify shared
    YourNode->>YourNode: _exec(prep_res)
    YourNode->>YourNode: exec(prep_res)
    Note right of YourNode: Your exec logic runs
    YourNode->>YourNode: post(shared, prep_res, exec_res)
    Note right of YourNode: Your post logic runs
    YourNode-->>SharedData: Access/Modify shared
    YourNode-->>User: Return post_res
    deactivate YourNode
end
```

Essentially, the internal `_run` method calls `prep`, then calls `_exec` (which calls your `exec`), and finally calls `post`, passing the results along the way.

Let's look at the relevant part of the `BaseNode` code:

```python
# Simplified from pocketflow/__init__.py

class BaseNode:
    # ... (init, set_params, add_successor omitted for brevity) ...
    
    def prep(self, shared): 
        pass # Default is to do nothing

    def exec(self, prep_res): 
        pass # Default is to do nothing

    def post(self, shared, prep_res, exec_res): 
        pass # Default is to do nothing

    def _exec(self, prep_res): 
        # This internal method just calls your exec
        return self.exec(prep_res) 

    def _run(self, shared):
        # 1. Call prep
        p = self.prep(shared) 
        # 2. Call _exec (which calls your exec)
        e = self._exec(p)      
        # 3. Call post and return its result
        return self.post(shared, p, e) 

    def run(self, shared): 
        # The public method you call
        # ... (warning about successors omitted) ...
        return self._run(shared)
```

**Explanation:**

*   `_run` is the core internal method that sequences the calls to `prep`, `_exec`, and `post`.
*   `_exec` simply calls the `exec` method you defined. (We'll see why this extra step exists shortly).
*   `run` is the public method you use, which mainly just calls `_run`.

## Introducing `Node`: Adding Automatic Retries

`BaseNode` is great for simple steps. But what if a step might fail sometimes? For example, imagine your `exec` method tries to download a file, but the network connection briefly drops. The step fails, and your whole workflow might stop!

This is where `Node` comes in. `Node` is a child of `BaseNode` (it inherits from `BaseNode`) and adds a crucial feature: **automatic retries for the `exec` method.**

When you use `Node` instead of `BaseNode`, if your `exec` method raises an error (an "exception"), `Node` won't give up immediately. It will *retry* running `exec` automatically!

You can control this behavior with two parameters when creating a `Node`:

1.  `max_retries`: The maximum number of times to *attempt* running `exec`. A value of 1 means it runs once (no retries). A value of 3 means it runs once, and if it fails, it tries again up to two more times (total 3 attempts). Default is 1.
2.  `wait`: The number of seconds to wait between retry attempts. Default is 0 (retry immediately).

Let's make a node that simulates a sometimes-failing network connection:

```python
import time
import random
from pocketflow import Node # Import Node this time!

shared_data = {}

class UnreliableDownloadNode(Node):
    def __init__(self):
        # Initialize Node with retries!
        # Try up to 3 times, wait 1 second between tries.
        super().__init__(max_retries=3, wait=1) 
        self.attempt_counter = 0

    def prep(self, shared):
        print("Prep: Finding download URL...")
        return "http://example.com/data.zip"

    def exec(self, prep_res):
        self.attempt_counter += 1
        print(f"Exec (Attempt {self.attempt_counter}/{self.max_retries}): Trying to download {prep_res}...")
        
        # Simulate random failure
        if random.random() < 0.6: # 60% chance to fail
            print(" -> Network Error! Download failed this time.")
            raise ConnectionError("Failed to connect") 
        
        print(" -> Success! Download complete.")
        return "File Content"

    def post(self, shared, prep_res, exec_res):
        print(f"Post: Saved '{exec_res}'")

# Create an instance
download_step = UnreliableDownloadNode()

# Run it! You might see it retry.
print("Running UnreliableDownloadNode:")
try:
    download_step.run(shared_data)
    print("DownloadNode finished successfully.")
except ConnectionError:
    print("DownloadNode failed after all retries.")

```

**Explanation:**

1.  We import `Node` instead of `BaseNode`.
2.  In `__init__`, we call `super().__init__(max_retries=3, wait=1)` to configure the retry behavior.
3.  In `exec`, we simulate a failure by randomly raising a `ConnectionError`.
4.  When you run this code, you'll likely see the "Exec" message print multiple times if the random check fails, demonstrating the retries. It waits 1 second between attempts.
5.  If it fails all 3 times, the `ConnectionError` will eventually be raised out of the `.run()` call (which is why we added the `try...except` block around the `.run()` call to catch it). If it succeeds within 3 tries, it proceeds to `post`.

*(We'll explore the retry mechanism, including what happens if all retries fail (`exec_fallback`), in more detail in the next chapter: [Retry Mechanism (Node)](02_retry_mechanism__node_.md).)*

## Internal Look: How `Node` Retries

The magic happens in the `Node`'s overridden `_exec` method. Remember how `BaseNode` had a simple `_exec` that just called `exec`? `Node` replaces that with a loop:

```python
# Simplified from pocketflow/__init__.py

class Node(BaseNode):
    def __init__(self, max_retries=1, wait=0):
        super().__init__() # Call BaseNode's init
        self.max_retries = max_retries
        self.wait = wait
        self.cur_retry = 0 # Track current attempt

    def exec_fallback(self, prep_res, exc):
        # Called if all retries fail. Default is to re-raise the error.
        raise exc 

    def _exec(self, prep_res):
        # Override BaseNode's _exec
        for self.cur_retry in range(self.max_retries):
            try:
                # Attempt to run the user's exec method
                return self.exec(prep_res) 
            except Exception as e:
                # If exec failed...
                print(f"DEBUG: Caught exception on attempt {self.cur_retry + 1}") # Added for clarity
                if self.cur_retry == self.max_retries - 1:
                    # If this was the last allowed attempt...
                    print("DEBUG: Max retries reached. Calling fallback.") # Added for clarity
                    return self.exec_fallback(prep_res, e) # Call fallback
                
                # If more retries are left, wait if needed
                if self.wait > 0:
                    print(f"DEBUG: Waiting {self.wait}s before next retry.") # Added for clarity
                    time.sleep(self.wait) 
        # This part should theoretically not be reached due to return/raise inside loop
```

**Explanation:**

*   The `Node`'s `_exec` method loops up to `self.max_retries` times.
*   Inside the loop, it uses a `try...except` block to call the actual `self.exec` (the one you defined in your subclass).
*   If `self.exec` succeeds, the loop exits, and the result is returned.
*   If `self.exec` raises an `Exception`, the `except` block catches it.
*   It checks if this was the last retry attempt. If yes, it calls `self.exec_fallback`.
*   If more retries are available, it waits (`time.sleep`) if `self.wait > 0`, and the loop continues for the next attempt.

## Conclusion

You've learned about the most fundamental concept in PocketFlow: the **Node**!

*   **`BaseNode`** is the blueprint for a single step in a workflow, defined by the `prep`, `exec`, and `post` methods.
*   **`Node`** inherits from `BaseNode` and adds automatic **retry** logic to the `exec` method, making your steps more resilient to temporary failures.

Nodes are the individual instructions in your automation recipe. You define *what* each step does using these classes.

But how do we handle failures more gracefully? And how do we link these individual steps together to form a complete workflow? We'll dive deeper into the retry mechanism in the next chapter!

**Next Up:** [Chapter 2: Retry Mechanism (Node)](02_retry_mechanism__node_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)