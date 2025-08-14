# Chapter 3: Connecting the Dots - Orchestrating Steps with Flow

In the previous chapters, we learned how to create individual steps for our workflow using [Node (BaseNode, Node)](01_node__basenode__node_.md) and how to make those steps more resilient with the [Retry Mechanism (Node)](02_retry_mechanism__node_.md).

Think back to our recipe analogy. We now know how to write instructions for individual steps like "Chop Vegetables" (`Node`) and even how to handle problems like a dull knife ("Try chopping again", Retry Mechanism). But how do we put the whole recipe together? How do we know to chop *before* sautéing?

If you just have individual `Node` instructions, running them in the right order is up to you. You'd have to manually call `.run()` on `Node A`, then `.run()` on `Node B`, and somehow pass information between them. This gets complicated quickly!

We need something that acts like the full recipe card – something that knows the sequence of steps and how to move from one to the next. That's precisely what a **`Flow`** does in PocketFlow!

## What is a Flow? The Recipe Card

A `Flow` orchestrates the execution of your connected `Node`s.

*   It knows where to **start** (the first `Node`).
*   It runs the current `Node`.
*   It looks at the result (the "action") returned by the `Node`'s `post` method.
*   Based on that action, it decides which `Node` to run **next**.
*   It keeps going until there are no more steps.
*   It automatically manages passing the `shared` dictionary between nodes, so they can easily share information.

Think of it as the master conductor of your workflow orchestra, telling each instrument (Node) when and what to play.

## Building a Simple Two-Step Flow

Let's create a simple workflow:
1.  **Step 1:** Get the user's name.
2.  **Step 2:** Greet the user by name.

We'll need two `Node`s and a `Flow` to connect them.

**Step 1: Define the Nodes**

```python
from pocketflow import Node, Flow # Import Node and Flow
import time 

# A dictionary to share data between nodes
shared_data = {'user_name': None} 

class GetNameNode(Node):
    def prep(self, shared):
        print("GetNameNode: Preparing...")
        # Nothing much to prepare here
        
    def exec(self, prep_res):
        print("GetNameNode: Getting user name...")
        # In a real app, we might ask the user
        name = "Alice" 
        return name # Return the name found

    def post(self, shared, prep_res, exec_res):
        print(f"GetNameNode: Storing name '{exec_res}' in shared data.")
        # Store the name in the shared dictionary
        shared['user_name'] = exec_res 
        # We don't return anything specific, so Flow uses "default" action
        
class GreetUserNode(Node):
    def prep(self, shared):
        print("GreetUserNode: Preparing...")
        # Get the name from the shared dictionary
        name_from_shared = shared.get('user_name', 'Guest') 
        return name_from_shared # Pass name to exec

    def exec(self, prep_res):
        print(f"GreetUserNode: Generating greeting for '{prep_res}'...")
        greeting = f"Hello, {prep_res}!"
        return greeting # Return the greeting

    def post(self, shared, prep_res, exec_res):
        print(f"GreetUserNode: Displaying greeting: {exec_res}")
        # Nothing more to do after this node
```

**Explanation:**

1.  We import `Node` and `Flow`.
2.  We define `shared_data` which will be passed through the `Flow`.
3.  `GetNameNode`: Finds a name in `exec` and stores it in `shared['user_name']` during `post`.
4.  `GreetUserNode`: Retrieves the name from `shared` during `prep` and uses it to create a greeting in `exec`.
5.  Crucially, `GetNameNode.post` doesn't explicitly `return` a value. When a `post` method returns `None` (the default), `Flow` interprets this as the `"default"` action.

**Step 2: Connect the Nodes and Create the Flow**

Now, let's link these steps together like adding arrows on our recipe card.

```python
# Create instances of our nodes
get_name_step = GetNameNode()
greet_user_step = GreetUserNode()

# Connect them: get_name_step runs first, then greet_user_step
# The '>>' operator adds greet_user_step as the 'default' successor
get_name_step >> greet_user_step 

# Create the Flow, telling it where to start
greeting_flow = Flow(start=get_name_step) 
```

**Explanation:**

1.  We create instances of our two nodes.
2.  `get_name_step >> greet_user_step`: This is the magic! The `>>` operator is shorthand for connecting nodes. It tells PocketFlow: "After `get_name_step` finishes with the `default` action, run `greet_user_step` next."
3.  `greeting_flow = Flow(start=get_name_step)`: We create the `Flow` object and tell it that `get_name_step` is the first node to execute.

**Step 3: Run the Flow**

```python
# Now, run the entire flow!
print("--- Running the Greeting Flow ---")
greeting_flow.run(shared_data) 
print("--- Greeting Flow Finished ---")

# Check the shared data after the flow
print(f"Shared data after flow: {shared_data}") 
```

**Explanation:**

1.  We call `.run(shared_data)` on the `greeting_flow` object, *not* on the individual nodes.
2.  The `Flow` takes care of running `get_name_step`, passing `shared_data` to it.
3.  When `get_name_step.post` finishes (returning `None`, meaning "default" action), the `Flow` sees that `greet_user_step` is the successor for the "default" action.
4.  The `Flow` then runs `greet_user_step`, passing the *same* `shared_data` dictionary (which now contains the user name) to it.
5.  Since `greet_user_step` has no successors defined, the flow ends after it finishes.

**Expected Output:**

```text
--- Running the Greeting Flow ---
GetNameNode: Preparing...
GetNameNode: Getting user name...
GetNameNode: Storing name 'Alice' in shared data.
GreetUserNode: Preparing...
GreetUserNode: Generating greeting for 'Alice'...
GreetUserNode: Displaying greeting: Hello, Alice!
--- Greeting Flow Finished ---
Shared data after flow: {'user_name': 'Alice'}
```

Notice how the `Flow` automatically handled the sequence and passed the `shared_data` between the nodes!

## How `Flow` Finds the Next Step

The key is the `successors` dictionary stored within each node and the "action" returned by `post`.

*   When you do `node_a >> node_b`, it's equivalent to `node_a.add_successor(node_b, action="default")`. This adds `node_b` to `node_a`'s internal `successors` dictionary under the key `"default"`.
*   When `node_a` runs inside a `Flow`, the `Flow` gets the return value from `node_a.post()`. Let's call this `action_result`.
*   The `Flow` then looks up `node_a.successors.get(action_result or "default")`.
    *   If `action_result` is `None` (like in our example), it looks for the key `"default"`.
    *   If `action_result` is a string (e.g., `"success"`, `"error"`), it looks for that specific key. (We'll see more on this in [Conditional Transitions](04_conditional_transitions.md)).
*   If a successor node is found for that action, the `Flow` makes that the *next* node to run.
*   If no successor is found for the given action, the `Flow` stops.

## Internal Look: How `Flow.run()` Works

When you call `flow.run(shared)`, it doesn't do much itself besides maybe some setup (`prep`) and cleanup (`post`). The real work happens in an internal orchestration method (simplified here as `_orch`).

```mermaid
sequenceDiagram
    participant User
    participant MyFlow as Flow (greeting_flow)
    participant GetName as GetNameNode
    participant GreetUser as GreetUserNode
    participant SharedData as shared_data

    User->>MyFlow: run(shared_data)
    activate MyFlow
    MyFlow->>MyFlow: _run(shared_data)
    MyFlow->>MyFlow: _orch(shared_data) # Start orchestration
    Note over MyFlow: Current Node = start node (GetName)
    loop Until No Next Node
        MyFlow->>GetName: _run(shared_data) # Run current node
        activate GetName
        Note over GetName: prep, exec, post run...
        GetName-->>SharedData: Modify shared_data
        GetName-->>MyFlow: Return action ("default")
        deactivate GetName
        MyFlow->>MyFlow: get_next_node(GetName, "default")
        Note over MyFlow: Found GreetUser as next node
        MyFlow->>GreetUser: _run(shared_data) # Run next node
        activate GreetUser
        Note over GreetUser: prep, exec, post run...
        GreetUser-->>MyFlow: Return action ("default")
        deactivate GreetUser
        MyFlow->>MyFlow: get_next_node(GreetUser, "default")
        Note over MyFlow: No successor found, Flow ends.
    end
    MyFlow-->>User: Return result of Flow's post
    deactivate MyFlow
```

**Code Reference:**

Let's examine the relevant parts of the `Flow` class in `pocketflow/__init__.py`:

```python
# Simplified from pocketflow/__init__.py
import copy, warnings

class Flow(BaseNode): # Flow is also a type of BaseNode
    def __init__(self, start):
        super().__init__()
        self.start = start # Store the starting node

    def get_next_node(self, curr, action):
        # Find successor based on action ('None' becomes 'default')
        nxt = curr.successors.get(action or "default") 
        if not nxt and curr.successors:
             # Optional: Warn if action has no path but others exist
            warnings.warn(f"Flow ends: '{action}' not found...") 
        return nxt # Return the next node, or None

    def _orch(self, shared, params=None):
        # Orchestration logic
        curr = copy.copy(self.start) # Start with a copy of the start node
        p = (params or {**self.params}) # Handle parameters (ignore for now)
        
        while curr: # Loop as long as there's a current node
            curr.set_params(p) # Set parameters on the node
            
            # *** Run the current node ***
            action = curr._run(shared) # Calls node's prep/exec/post
            
            # *** Find the next node ***
            curr = copy.copy(self.get_next_node(curr, action)) # Get next based on action
            # Using copy.copy ensures state isn't accidentally shared between runs

    def _run(self, shared):
        # Flow's own run logic
        pr = self.prep(shared) # Run Flow's prep (optional)
        self._orch(shared) # *** Call the orchestrator ***
        return self.post(shared, pr, None) # Run Flow's post (optional)

    def run(self, shared):
        # Public run method just calls internal _run
        return self._run(shared)
        
    # Flow cannot have its own exec method
    def exec(self, prep_res): 
        raise RuntimeError("Flow can't exec.") 
```

**Explanation:**

1.  `__init__`: Stores the `start` node you provide.
2.  `run`: Calls the internal `_run`.
3.  `_run`: Calls the Flow's *own* `prep`, then calls `_orch` to run the sequence of nodes, and finally calls the Flow's *own* `post`.
4.  `_orch`: This is the heart.
    *   It starts with a `copy` of the `start` node. Using `copy.copy` is important to prevent nodes from retaining state across different runs of the *same* flow if the flow were executed multiple times.
    *   It enters a `while curr:` loop that continues as long as `curr` (the current node) is not `None`.
    *   Inside the loop, it calls `curr._run(shared)` to execute the current node's `prep`, `exec`, and `post`. The result of `post` is stored in `action`.
    *   It then calls `self.get_next_node(curr, action)` to find the next node based on the `action`.
    *   It updates `curr` to be a `copy` of the next node found. If `get_next_node` returns `None`, the loop condition `while curr:` becomes false, and the orchestration ends.
5.  `get_next_node`: Looks inside the current node's (`curr`) `successors` dictionary for the key specified by `action`. If `action` is `None`, it uses `"default"` as the key. It returns the found successor node or `None`.

## Conclusion

You've now learned how to connect individual `Node` steps into a complete sequence using **`Flow`**.

*   A `Flow` acts like a recipe card, orchestrating the execution of nodes.
*   You define a `start` node where the flow begins.
*   Nodes are connected using the `>>` operator (for the "default" transition).
*   The `Flow` automatically runs nodes in sequence, passing the `shared` dictionary between them.
*   The `Flow` uses the return value of a node's `post` method (the "action") to determine the next node to execute based on the defined `successors`.

So far, our flow is strictly linear: Step A always goes to Step B. But what if we want to make decisions? What if, after chopping vegetables, we want to *either* sauté them *or* roast them based on some condition? That's where conditional transitions come in, and we'll explore them next!

**Next Up:** [Chapter 4: Conditional Transitions](04_conditional_transitions.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)