# Chapter 2: Giving Steps a Second Chance - The Retry Mechanism (Node)

In [Chapter 1: Nodes - The Building Blocks of Your Workflow](01_node__basenode__node_.md), we learned about `BaseNode` for defining simple steps and got a first look at `Node`, which adds automatic retries.

Now, let's dive deeper into how those retries work and how you can handle situations where even retries aren't enough.

## Why Do We Need Retries? The Stubborn Lawnmower Problem

Imagine you're trying to start a lawnmower. You pull the cord (`exec`), but it sputters and dies (an error occurs). Do you give up immediately? Probably not! You wait a moment (`wait`), maybe check the fuel, and pull the cord again (retry). You might try this a few times (`max_retries`).

Sometimes, things just don't work on the first try, especially when dealing with external factors like:

*   **Network glitches:** A website might be temporarily unavailable.
*   **Busy services:** An API you're calling might be momentarily overloaded.
*   **Locked files:** A file you need to read might be briefly used by another process.

If a step in your workflow fails due to such temporary issues, you don't necessarily want the entire workflow to stop. It would be much better if the step could just *try again* automatically.

This is exactly what the **retry mechanism** in PocketFlow's `Node` class does! It makes your workflow steps more robust and resilient to temporary hiccups.

## `Node`: Your Resilient Worker

As we saw briefly in Chapter 1, `Node` is a special type of `BaseNode` designed for this resilience. When you create a `Node`, you can tell it *how* to retry:

1.  `max_retries`: The total maximum number of times to *attempt* the `exec` method.
    *   `max_retries=1` (the default): Try only once (no retries).
    *   `max_retries=3`: Try once, and if it fails, try up to two *more* times (3 attempts total).
2.  `wait`: The number of seconds to pause *between* failed attempts.
    *   `wait=0` (the default): Retry immediately.
    *   `wait=5`: Wait 5 seconds after a failure before trying again.

Let's revisit our unreliable download example from Chapter 1, focusing on the `Node` setup:

```python
# Remember to import Node
from pocketflow import Node
import time
import random

shared_data = {}

class UnreliableDownloadNode(Node):
    def __init__(self):
        # Configure retries when initializing the Node
        # Try up to 3 times total, wait 1 second between tries
        super().__init__(max_retries=3, wait=1) 
        self.attempt_counter = 0

    # prep, exec, post methods would go here...
    # (We'll fill them in next)
```

**Explanation:**

*   We inherit from `Node` instead of `BaseNode`.
*   In the `__init__` method, we call `super().__init__(...)` to pass the `max_retries` and `wait` configuration up to the `Node` base class.

## Only `exec` Gets Retried

It's important to understand that PocketFlow only retries the `exec` method.

*   `prep`: Runs **once** at the beginning. If `prep` fails, the node stops immediately, and `exec` is never called.
*   `exec`: Runs, and if it fails (raises an exception), it might be retried based on `max_retries` and `wait`.
*   `post`: Runs **once** at the end, *only if* `exec` eventually succeeds (either on the first try or after a successful retry). If `exec` fails on all attempts, `post` is skipped.

Think of it like this: You gather your tools (`prep`) only once. You might try pulling the lawnmower cord (`exec`) multiple times. Once it's running successfully, you put the tools away (`post`).

## What If All Retries Fail? Meet `exec_fallback`

Okay, so you've pulled the lawnmower cord the maximum number of times (`max_retries`), waited patiently between attempts (`wait`), but it still won't start. Now what? Do you just walk away defeated?

PocketFlow provides a "Plan B" called `exec_fallback`. This is an optional method you can add to your `Node` subclass.

*   **Purpose:** `exec_fallback` is called *only if* the `exec` method has failed on *all* its allowed attempts (`max_retries`).
*   **Arguments:** It receives the result from `prep` (`prep_res`) and the actual exception object (`exc`) that caused the final failure.
*   **What it does:** You can decide what happens next. Maybe you want to:
    *   Log a specific error message.
    *   Return a default value (e.g., `None`, or an empty list).
    *   Try a completely different, simpler action.
    *   Or, if you don't define `exec_fallback` (or if it re-raises the exception), the original error will stop the node's execution.

Let's add `exec_fallback` to our download node:

```python
import time
import random
from pocketflow import Node 

shared_data = {}

class RobustDownloadNode(Node):
    def __init__(self):
        super().__init__(max_retries=3, wait=1) # Try 3 times, wait 1s
        self.attempt_counter = 0

    def prep(self, shared):
        print("Prep: Finding download URL...")
        return "http://example.com/data.zip"

    def exec(self, prep_res):
        self.attempt_counter += 1
        print(f"Exec (Attempt {self.attempt_counter}/{self.max_retries}): Downloading {prep_res}...")
        
        # Simulate failure most of the time for demo
        if self.attempt_counter < self.max_retries : # Fail on first N-1 attempts
            print(" -> Network Error! Failed this time.")
            raise ConnectionError("Temporary failure") 
        
        print(" -> Success! Download complete on final attempt.")
        return "File Content"

    # NEW: Define the fallback method
    def exec_fallback(self, prep_res, exc):
        print(f"Fallback: All {self.max_retries} attempts failed for {prep_res}.")
        print(f" -> The error was: {exc}")
        # Instead of crashing, let's return a default value
        return None 

    def post(self, shared, prep_res, exec_res):
        # This runs only if exec or exec_fallback returns successfully
        if exec_res is not None:
            print(f"Post: Processing downloaded content: '{exec_res}'")
        else:
            print("Post: No content downloaded after fallback.")

# --- Scenario 1: Let's make it succeed on the last try ---
print("--- Running Scenario 1 (Success on last try) ---")
download_step_success = RobustDownloadNode()
# Manually set the node to succeed on the 3rd try (normally random)
# (This is just for predictable demo output)
download_step_success.exec = lambda prep_res: (
    RobustDownloadNode.exec(download_step_success, prep_res)
)
download_step_success.run(shared_data) 
print("--- Scenario 1 Finished ---\n")

# --- Scenario 2: Let's make it fail all tries ---
print("--- Running Scenario 2 (Fail all tries) ---")
download_step_fail = RobustDownloadNode()
# Force exec to always fail for demo
def always_fail_exec(self, prep_res):
    self.attempt_counter += 1
    print(f"Exec (Attempt {self.attempt_counter}/{self.max_retries}): Downloading {prep_res}...")
    print(" -> Network Error! Failed this time.")
    raise ConnectionError(f"Persistent failure on attempt {self.attempt_counter}")
download_step_fail.exec = always_fail_exec.__get__(download_step_fail, RobustDownloadNode)

download_step_fail.run(shared_data)
print("--- Scenario 2 Finished ---")

```

**Explanation:**

1.  We added the `exec_fallback` method. It prints a message indicating failure and returns `None` as a default result.
2.  In `post`, we now check if `exec_res` is `None` to know if the fallback was used.
3.  **Scenario 1:** We run the node normally (well, tweaked slightly to ensure it *fails twice* then succeeds on the third try for demonstration). You'll see `exec` run three times, then `post` runs with the successful "File Content".
4.  **Scenario 2:** We force the `exec` method to *always* fail. You'll see `exec` run three times, then `exec_fallback` is called, and finally `post` runs, indicating `None` was returned.

**Expected Output:**

```text
--- Running Scenario 1 (Success on last try) ---
Prep: Finding download URL...
Exec (Attempt 1/3): Downloading http://example.com/data.zip...
 -> Network Error! Failed this time.
Exec (Attempt 2/3): Downloading http://example.com/data.zip...
 -> Network Error! Failed this time.
Exec (Attempt 3/3): Downloading http://example.com/data.zip...
 -> Success! Download complete on final attempt.
Post: Processing downloaded content: 'File Content'
--- Scenario 1 Finished ---

--- Running Scenario 2 (Fail all tries) ---
Prep: Finding download URL...
Exec (Attempt 1/3): Downloading http://example.com/data.zip...
 -> Network Error! Failed this time.
Exec (Attempt 2/3): Downloading http://example.com/data.zip...
 -> Network Error! Failed this time.
Exec (Attempt 3/3): Downloading http://example.com/data.zip...
 -> Network Error! Failed this time.
Fallback: All 3 attempts failed for http://example.com/data.zip.
 -> The error was: Persistent failure on attempt 3
Post: No content downloaded after fallback.
--- Scenario 2 Finished ---
```

## How Retries Work Under the Hood

The magic happens inside the `Node` class's internal `_exec` method (remember, `Node` overrides the simpler `_exec` from `BaseNode`).

Here's a conceptual flow:

```mermaid
sequenceDiagram
    participant Runner as Node Runner (_run)
    participant InternalExec as Node (_exec)
    participant YourExec as Your Node (exec)
    participant Waiter as time.sleep()
    participant YourFallback as Your Node (exec_fallback)

    Runner->>InternalExec: Call _exec(prep_result)
    activate InternalExec
    InternalExec->>YourExec: Attempt 1: Call exec(prep_result)
    activate YourExec
    alt Success
        YourExec-->>InternalExec: Return result
        InternalExec-->>Runner: Return result
    else Failure (Exception)
        YourExec-->>InternalExec: Raise Exception E1
        deactivate YourExec
        alt Retries Left (e.g., Attempt 1 of 3)
            InternalExec->>Waiter: Wait for 'wait' seconds (if wait > 0)
            activate Waiter
            Waiter-->>InternalExec: Done waiting
            deactivate Waiter
            InternalExec->>YourExec: Attempt 2: Call exec(prep_result)
            activate YourExec
            alt Success
                 YourExec-->>InternalExec: Return result
                 InternalExec-->>Runner: Return result
            else Failure (Exception)
                 YourExec-->>InternalExec: Raise Exception E2
                 deactivate YourExec
                 Note over InternalExec: More retries? Loop continues...
            end
        else Last Retry Attempt (e.g., Attempt 3 of 3)
             InternalExec->>YourFallback: Call exec_fallback(prep_result, E3)
             activate YourFallback
             YourFallback-->>InternalExec: Return fallback_result
             deactivate YourFallback
             InternalExec-->>Runner: Return fallback_result
        end
    end
    deactivate InternalExec
    deactivate YourExec
```

**Code Reference:**

Let's look again at the simplified `Node` code from `pocketflow/__init__.py`:

```python
# Simplified from pocketflow/__init__.py

class Node(BaseNode):
    def __init__(self, max_retries=1, wait=0):
        super().__init__() 
        self.max_retries = max_retries
        self.wait = wait
        # self.cur_retry is used internally

    def exec_fallback(self, prep_res, exc):
        # Default fallback: re-raise the error that caused the failure
        raise exc 

    def _exec(self, prep_res):
        # This overrides BaseNode._exec
        for self.cur_retry in range(self.max_retries): # Loop up to max_retries times
            try:
                # Try running the user's exec method
                return self.exec(prep_res) 
            except Exception as e:
                # If exec raised an error...
                if self.cur_retry == self.max_retries - 1:
                    # Is this the very last attempt?
                    # If yes, call the fallback method
                    return self.exec_fallback(prep_res, e) 
                
                # If not the last attempt, wait if specified
                if self.wait > 0:
                    time.sleep(self.wait) 
        # (Code should not reach here due to return/raise in the loop)

```

**Explanation:**

1.  The `_exec` method uses a `for` loop that runs from `0` up to `max_retries - 1`.
2.  Inside the loop, a `try...except` block wraps the call to `self.exec(...)` (your implementation).
3.  If `self.exec` succeeds, its result is immediately returned, and the loop stops.
4.  If `self.exec` raises *any* `Exception`, the `except` block catches it (`e`).
5.  It checks if `self.cur_retry` (the current loop iteration count) is equal to `self.max_retries - 1`. If true, it means this was the final allowed attempt. In this case, it calls `self.exec_fallback(...)` and returns whatever the fallback returns.
6.  If it wasn't the last attempt, it checks if `self.wait` is greater than 0. If so, it pauses execution for that many seconds using `time.sleep(self.wait)`.
7.  The loop then continues to the next iteration for the next retry attempt.

## Conclusion

You've now learned how PocketFlow's `Node` class helps you build more robust workflows using its built-in **retry mechanism**:

*   Use `Node` instead of `BaseNode` when a step might face temporary failures.
*   Configure `max_retries` and `wait` in `__init__` to control retry behavior.
*   Only the `exec` method is retried; `prep` and `post` run once.
*   Implement the optional `exec_fallback` method to define custom behavior when all retries fail, preventing your workflow from crashing unexpectedly.

This retry capability makes individual steps much stronger. But how do we connect these steps together to perform a sequence of actions? That's where Flows come in!

**Next Up:** [Chapter 3: Flow (Flow)](03_flow__flow_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)