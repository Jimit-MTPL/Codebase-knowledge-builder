# Chapter 4: Making Choices - Conditional Transitions

In [Chapter 3: Flow (Flow)](03_flow__flow_.md), we learned how to connect our `Node` steps together using a `Flow` to create a sequence, like following a recipe step-by-step. We used the `>>` operator to say "after this step, do that step next".

But what if our recipe isn't strictly linear? Sometimes, recipes have choices: "If the mixture is too dry, add more milk; otherwise, proceed to baking." How can we represent these kinds of decisions or branches in our PocketFlow workflows?

That's where **Conditional Transitions** come in! They allow a `Flow` to take different paths based on the outcome of a specific `Node`.

## Why Do We Need Choices? The Fork in the Road

Imagine a workflow that checks if a number is even or odd.
*   If the number is even, we want to perform one action (like dividing it by 2).
*   If the number is odd, we want to perform a different action (like multiplying it by 3).

A simple linear `Flow` like `CheckNumber >> ProcessNumber` can't handle this. We need a way for the `CheckNumber` step to tell the `Flow` *which* path to take next: the "even" path or the "odd" path.

## Signaling the Choice: The "Action" String

How does a `Node` tell the `Flow` which path to choose? It does this by **returning a specific string** from its `post` method. We call this string the **"action"**.

Remember from Chapter 3 that if `post` returns `None` (or nothing), the `Flow` assumes the action is `"default"` and looks for the successor defined using `>>`.

Now, we can make our `post` method return a meaningful string like `"even"`, `"odd"`, `"success"`, `"error"`, or any other custom label we want.

```python
from pocketflow import Node

class CheckNumberNode(Node):
    # ... prep and exec methods ...
    def prep(self, shared):
        print("CheckNumberNode: Getting number from shared data.")
        return shared.get('number_to_check', 0) # Get number or default to 0

    def exec(self, prep_res):
        print(f"CheckNumberNode: Checking if {prep_res} is even or odd.")
        is_even = (prep_res % 2 == 0)
        return is_even # Return True if even, False if odd

    def post(self, shared, prep_res, exec_res):
        # exec_res is True or False
        if exec_res:
            print("CheckNumberNode: Number is even. Signaling 'even'.")
            return "even" # <--- Return the action string!
        else:
            print("CheckNumberNode: Number is odd. Signaling 'odd'.")
            return "odd"  # <--- Return a different action string!
```

**Explanation:**

1.  The `prep` method gets the number from the `shared` dictionary.
2.  The `exec` method checks if the number is even and returns `True` or `False`.
3.  The `post` method checks the result from `exec`.
    *   If the number was even (`exec_res` is `True`), it returns the string `"even"`.
    *   If the number was odd (`exec_res` is `False`), it returns the string `"odd"`.

This returned string is the signal the `Flow` will use to decide the next step.

## Defining the Paths: The `node - "action" >> next_node` Syntax

Okay, our `CheckNumberNode` can now signal `"even"` or `"odd"`. How do we tell the `Flow` what to do for each signal?

We use a slightly different syntax when connecting nodes:

`starting_node - "action_string" >> next_node_for_that_action`

Let's break it down:

*   `starting_node`: The node whose `post` method returns the action string.
*   `-`: The minus sign links the node to the specific action.
*   `"action_string"`: The exact string that `post` might return (e.g., `"even"`, `"odd"`).
*   `>>`: The familiar operator links the action to the next node.
*   `next_node_for_that_action`: The node that should run if `post` returns that specific `action_string`.

You can define multiple paths originating from the same node, one for each possible action string.

**Contrast with Default Transition:**

*   `node_a >> node_b`: This is for the `"default"` action (when `post` returns `None`).
*   `node_a - "specific_action" >> node_c`: This is for the `"specific_action"` (when `post` returns `"specific_action"`).

## Putting It All Together: The Even/Odd Flow

Let's build our complete example workflow:

**1. Define All Nodes:**

```python
from pocketflow import Node, Flow

# Shared data will hold the number
shared_data = {'number_to_check': 0} 

# Node 1: Checks the number and returns "even" or "odd"
class CheckNumberNode(Node):
    def prep(self, shared):
        print("CheckNumber: Getting number...")
        return shared.get('number_to_check', 0) 
    def exec(self, prep_res):
        print(f"CheckNumber: Checking {prep_res}...")
        return (prep_res % 2 == 0) # True if even
    def post(self, shared, prep_res, exec_res):
        action = "even" if exec_res else "odd"
        print(f"CheckNumber: Result is '{action}'.")
        shared['original_number'] = prep_res # Store original for later use
        return action # Return the action string!

# Node 2: Runs if the number is even
class ProcessEvenNode(Node):
    def exec(self, prep_res): # We don't need prep/post here for simplicity
        number = shared_data['original_number']
        result = number / 2
        print(f"ProcessEven: {number} / 2 = {result}")
        shared_data['result'] = result

# Node 3: Runs if the number is odd
class ProcessOddNode(Node):
    def exec(self, prep_res): # We don't need prep/post here for simplicity
        number = shared_data['original_number']
        result = number * 3 + 1 # A common operation in some math problems
        print(f"ProcessOdd: {number} * 3 + 1 = {result}")
        shared_data['result'] = result
```

**2. Create Instances and Define Transitions:**

```python
# Create instances of the nodes
check_num_step = CheckNumberNode()
process_even_step = ProcessEvenNode()
process_odd_step = ProcessOddNode()

# Define the conditional transitions!
check_num_step - "even" >> process_even_step
check_num_step - "odd"  >> process_odd_step

# Create the Flow, starting at the check step
number_flow = Flow(start=check_num_step) 
```

**Explanation:**

1.  We create instances of our three nodes.
2.  `check_num_step - "even" >> process_even_step`: This tells the `Flow`: If `check_num_step.post` returns `"even"`, then run `process_even_step` next.
3.  `check_num_step - "odd" >> process_odd_step`: This tells the `Flow`: If `check_num_step.post` returns `"odd"`, then run `process_odd_step` next.
4.  We create the `Flow` starting at `check_num_step`.

**3. Run the Flow:**

Let's try running it with an even number and then an odd number.

```python
# Scenario 1: Input is an even number
print("--- Running Flow with number 10 ---")
shared_data = {'number_to_check': 10} 
number_flow.run(shared_data)
print(f"Final result in shared data: {shared_data.get('result')}\n")

# Scenario 2: Input is an odd number
print("--- Running Flow with number 7 ---")
shared_data = {'number_to_check': 7} 
number_flow.run(shared_data)
print(f"Final result in shared data: {shared_data.get('result')}")
```

**Expected Output:**

```text
--- Running Flow with number 10 ---
CheckNumber: Getting number...
CheckNumber: Checking 10...
CheckNumber: Result is 'even'.
ProcessEven: 10 / 2 = 5.0
Final result in shared data: 5.0

--- Running Flow with number 7 ---
CheckNumber: Getting number...
CheckNumber: Checking 7...
CheckNumber: Result is 'odd'.
ProcessOdd: 7 * 3 + 1 = 22
Final result in shared data: 22
```

Success! The `Flow` correctly followed the "even" path for the number 10 and the "odd" path for the number 7, based on the action string returned by `CheckNumberNode`.

## How It Works Internally

So, how does the `node - "action" >> next_node` syntax work, and how does the `Flow` use the action?

**1. Connecting the Nodes:**

When you write `check_num_step - "even"`, PocketFlow creates a temporary, internal object (`_ConditionalTransition`) that holds onto `check_num_step` and the action string `"even"`.

Then, when you use `>> process_even_step` on that temporary object, the temporary object calls the `add_successor` method on the original `check_num_step`, passing it `process_even_step` and the action string `"even"`.

So, these two lines:

```python
check_num_step - "even" >> process_even_step
check_num_step - "odd"  >> process_odd_step
```

Result in `check_num_step` having an internal `successors` dictionary like this:

```python
# Inside check_num_step after connections are made:
self.successors = {
    "even": process_even_step, # instance of ProcessEvenNode
    "odd":  process_odd_step   # instance of ProcessOddNode
}
```

Remember that `node_a >> node_b` is just shorthand for `node_a - "default" >> node_b`.

**2. Flow Execution:**

When the `Flow` runs, its internal `_orch` method does the following (as we saw in Chapter 3, but now considering actions):

```mermaid
sequenceDiagram
    participant FlowOrch as Flow (_orch)
    participant CheckNode as CheckNumberNode
    participant EvenNode as ProcessEvenNode
    participant OddNode as ProcessOddNode
    participant Shared as shared_data

    FlowOrch->>CheckNode: _run(Shared)
    activate CheckNode
    Note over CheckNode: prep, exec, post run...
    CheckNode-->>FlowOrch: Return action="even" (or "odd")
    deactivate CheckNode
    FlowOrch->>FlowOrch: get_next_node(CheckNode, "even")
    Note over FlowOrch: Looks up "even" in CheckNode.successors
    FlowOrch->>EvenNode: _run(Shared)  // Chooses EvenNode
    activate EvenNode
    Note over EvenNode: Runs its logic...
    EvenNode-->>FlowOrch: Return action=None ("default")
    deactivate EvenNode
    FlowOrch->>FlowOrch: get_next_node(EvenNode, None)
    Note over FlowOrch: No successor for "default". Flow ends.
```

The crucial part is the `get_next_node` method within the `Flow`. It takes the node that just finished (`curr`) and the `action` string returned by its `post` method. It then looks up that exact `action` (or `"default"` if the action is `None`) in the `curr.successors` dictionary.

**Code Reference:**

Let's look at the relevant code snippets from `pocketflow/__init__.py`:

```python
# In BaseNode class:
def __sub__(self,action):
    # When you use 'node - "action_string"'
    if isinstance(action,str): 
        # Create a temporary helper object
        return _ConditionalTransition(self,action) 
    raise TypeError("Action must be a string")

def add_successor(self,node,action="default"):
    # Adds the node to the successors dict under the action key
    if action in self.successors: 
        warnings.warn(f"Overwriting successor for action '{action}'")
    self.successors[action]=node
    return node # Return the added node (allows chaining)

# Temporary helper class:
class _ConditionalTransition:
    def __init__(self,src,action): 
        self.src,self.action=src,action # Store original node and action
    def __rshift__(self,tgt): 
        # When you use '>> target_node' on the temporary object
        # Call add_successor on the ORIGINAL source node
        return self.src.add_successor(tgt,self.action) 

# In Flow class:
def get_next_node(self,curr,action):
    # Find successor based on action ('None' becomes 'default')
    nxt=curr.successors.get(action or "default") 
    if not nxt and curr.successors: 
        warnings.warn(f"Flow ends: '{action}' not found in {list(curr.successors)}")
    return nxt # Return the next node, or None
```

**Explanation:**

1.  `BaseNode.__sub__`: This special method is called when you use the `-` operator. It checks if the right-hand side is a string (`action`) and creates the `_ConditionalTransition` helper object, passing itself (`self`, the source node) and the `action` string.
2.  `_ConditionalTransition.__rshift__`: This special method is called when you use the `>>` operator *on the temporary object*. It takes the target node (`tgt`). Crucially, it calls `add_successor` on the *original source node* (`self.src`), passing the target node (`tgt`) and the stored `action` string (`self.action`).
3.  `Flow.get_next_node`: As seen before, this method directly uses the `action` string (or `"default"` if `action` is `None`) to look up the next node in the current node's `successors` dictionary.

This clever use of Python's operator overloading (`-` and `>>`) provides a clean and intuitive syntax for defining these conditional paths.

## Conclusion

You've learned how to create workflows that make decisions using **Conditional Transitions**!

*   Nodes can signal different outcomes by returning specific **action strings** from their `post` method.
*   You define the different paths using the `node - "action" >> next_node` syntax.
*   The `Flow` uses the returned action string to look up the correct successor node in the node's `successors` dictionary.
*   This allows you to build complex, branching workflows that can react dynamically based on the results of previous steps.

Our workflows are becoming more powerful! But so far, everything runs sequentially – one step after another. What if some steps could run *at the same time* to speed things up? In the next chapter, we'll explore how PocketFlow handles running tasks concurrently.

**Next Up:** [Chapter 5: Asynchronous Execution (AsyncNode, AsyncFlow)](05_asynchronous_execution__asyncnode__asyncflow_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)