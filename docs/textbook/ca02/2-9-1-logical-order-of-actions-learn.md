---
title: 2.9.1 Logical order of actions within processes
description: Determine a logical order for actions using sequence, selection and iteration, and justify dependencies, decisions and repetition through traces.
---

# 2.9.1 Logical order of actions within processes

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-1-order-of-code.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    This page uses **actions** in the handbook's terminology when discussing sequence, selection and iteration. The focus is determining how those actions fit together to produce the required process.

## What you will learn

You will determine a logical order for actions within a process, addressing **2.9.1**. You will:

- Identify actions and the information they depend on.
- Put actions into a suitable sequence.
- Place decisions so that only the appropriate actions occur.
- Arrange repeated actions, including initialisation, updating and termination.
- Trace a process and justify why its order meets the requirements.

This page focuses on correct process behaviour. The [order of operations](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-2-order-operations.md) and [ordering actions for efficiency](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-4-determine-order.md) are separate aspects.

## Start with a problem

A booking process must read a requested quantity, check whether enough places are available, calculate the fee and confirm an accepted booking.

What happens if it confirms the booking before checking capacity? What happens if it calculates the fee before obtaining the quantity? The necessary actions may all be present, but their order can still produce an incorrect result.

Correctness depends on **when an action occurs**, **which condition allows it to occur**, and **how many times it occurs**.

## Sequence, selection and iteration

### Explanation

| Action    | Role within a process                             | Example                                                               |
| --------- | ------------------------------------------------- | --------------------------------------------------------------------- |
| Sequence  | Actions occur in a defined order.                 | Obtain quantity, calculate fee, then display the fee.                 |
| Selection | A condition determines which actions occur.       | Confirm only if capacity is sufficient; otherwise reject the request. |
| Iteration | Actions repeat according to a count or condition. | Process every quantity in a list of bookings.                         |

A process can combine all three. An action inside a selection may contain iteration, and a repeated action may itself include decisions. The arrangement must follow the requirement rather than a memorised template.

!!! note "Read source code and execution order separately"
Source code is written in an order, but selection can skip a block and iteration can execute a block repeatedly. To determine what happens, follow the executed path and track changing values.

## Establish dependencies before ordering actions

### Explanation

An action has a **dependency** when it needs information or a state produced by an earlier action. A dependency gives a reason for an ordering decision.

| Action                                | What must already be available or established?        |
| ------------------------------------- | ----------------------------------------------------- |
| Calculate a booking fee               | An accepted quantity and the price per place.         |
| Decide whether capacity is sufficient | The requested quantity and current available places.  |
| Update available places               | A decision that the request can be accepted.          |
| Add to an accumulated total           | An initial total and the next value to include.       |
| Display a confirmation                | Evidence that the required booking actions completed. |

Some actions can occur in more than one valid order. Reading the price and reading the quantity may be independent, provided both are available before the fee is calculated. Do not claim there is only one correct sequence unless the dependencies require it.

!!! warning "Common mistake — the action exists, so its position does not matter"
A capacity check after confirmation is too late to control that confirmation. Likewise, initialising a total after adding a value can erase work already completed.

## Sequence: obtain information before using it

!!! example "Worked example — calculate and display a fee"
Requirement: calculate the fee for three places at £8 each and display the result.

    A suitable sequence is:

    1. Establish the price per place.
    2. Obtain the quantity.
    3. Calculate the fee using both values.
    4. Display the calculated fee.

    ```python
    price_per_place = 8
    quantity = 3
    fee = quantity * price_per_place
    print(f"Fee: £{fee}")
    ```

    Output:

    ```text
    Fee: £24
    ```

    Swapping the first two assignments would not change the result because they are independent. Moving the calculation before the quantity assignment would attempt to use information before it was established in this program.

The important explanation is “the calculation depends on the quantity and price”, rather than merely “input comes first”. Some processes use previously stored data instead of requesting new input, but the dependency remains.

## Selection: check before committing to an outcome

### Explanation

Selection connects a condition to the actions permitted by its result. Check that the condition uses the correct current values, that each action belongs in the appropriate branch, and that later actions do not accidentally bypass the decision.

!!! example "Worked example — accept only a request within capacity"
For this simplified process, `quantity` is already a valid positive integer. The example assumes one request is processed at a time and does not implement persistent storage or concurrent bookings.

    ```python
    def book_places(quantity, available):
        if quantity <= available:
            fee = quantity * 8
            available = available - quantity
            message = f"Booking accepted. Fee: £{fee}."
        else:
            message = "Booking rejected: insufficient places."
        return available, message
    ```

    | Request | Starting places | Decision | Returned places | Message |
    |---|---|---|---|---|
    | 3 | 5 | Accept | 2 | Booking accepted. Fee: £24. |
    | 6 | 5 | Reject | 5 | Booking rejected: insufficient places. |
    | 5 | 5 | Accept | 0 | Booking accepted. Fee: £40. |

    The capacity decision occurs before the update. Rejection does not reduce availability or produce an acceptance message. The fee calculation belongs to the accepted branch in this process.

!!! warning "Common mistake — confirmation outside the decision"
A confirmation printed after an `if/else` block will run after either branch unless another part of the process prevents it. Place the message within the appropriate path or return an outcome that the caller checks correctly.

For a real booking service, confirmation must also depend on successful completion of the required storage or transaction. A capacity decision alone does not establish that a booking has been saved.

## Iteration: initialise, process and finish in the right places

### Explanation

Repeated processing often requires three distinctions:

- Actions that occur **before** repetition, such as initialising an accumulator.
- Actions that occur **during** each repetition, such as adding one item's quantity.
- Actions that occur **after** repetition, such as displaying the completed total.

An **accumulator** holds a developing result. Its initialisation and update must be placed so that earlier contributions are retained.

!!! example "Worked example — total quantities across bookings"
Requirement: add all the quantities in `[2, 3, 1]` and display one final total.

    ```python
    quantities = [2, 3, 1]
    total = 0
    for quantity in quantities:
        total = total + quantity
    print(f"Total places: {total}")
    ```

    | Point | Current quantity | Total afterwards |
    |---|---|---|
    | Before the loop | — | 0 |
    | First iteration | 2 | 2 |
    | Second iteration | 3 | 5 |
    | Third iteration | 1 | 6 |
    | After the loop | — | 6 |

    Output: `Total places: 6`.

    Initialising `total` inside the loop would reset it for each item, losing previous contributions. Printing inside the loop would produce intermediate totals rather than only the final result requested here.

### Condition-controlled repetition must make progress

A loop controlled by a condition needs a way for that condition eventually to become false when the task should finish. An update in the wrong position can repeat a value, skip a value or prevent termination.

!!! example "Worked example — update after processing the current value"
Requirement: process the values from `1` through `3` inclusive.

    ```python
    current = 1
    processed = []
    while current <= 3:
        processed.append(current)
        current = current + 1
    print(processed)
    ```

    Output: `[1, 2, 3]`.

    If the increment is moved before `append`, the output becomes `[2, 3, 4]`: the process skips the intended first value and processes a value beyond the intended range. The loop still terminates, but its order is logically wrong.

    If the increment is omitted entirely, `current` remains `1` and the condition stays true. Trace this version rather than running it without a controlled stopping mechanism.

## Combine actions into a complete process

!!! example "Worked example — process requests in arrival order"
A session begins with five places. Process requests `[3, 4, 2]` in their given order. Accept a request only if it fits the remaining capacity; reject it without changing availability otherwise. Inputs are already valid positive integers.

    ```python
    available = 5
    requests = [3, 4, 2]
    outcomes = []

    for quantity in requests:
        if quantity <= available:
            available = available - quantity
            outcomes.append("accepted")
        else:
            outcomes.append("rejected")

    print(outcomes)
    print(f"Places remaining: {available}")
    ```

    | Iteration | Quantity | Places before decision | Outcome | Places afterwards |
    |---|---|---|---|---|
    | 1 | 3 | 5 | Accepted | 2 |
    | 2 | 4 | 2 | Rejected | 2 |
    | 3 | 2 | 2 | Accepted | 0 |

    The output is `['accepted', 'rejected', 'accepted']`, followed by `Places remaining: 0`.

    **Sequence** establishes the starting state before processing. **Iteration** visits each request. **Selection** decides whether to accept it. Updating capacity inside the accepted branch ensures that each later request is checked against the remaining places.

    Reordering requests could change which bookings succeed. Arrival order is therefore part of this requirement, not an incidental detail that can be changed freely.

## Determine and justify an order

Use this approach when analysing a new process:

1. State the required outcome, including failure or rejection behaviour.
2. Identify the available inputs, starting state and required actions.
3. Identify dependencies: what must be known or completed before each action?
4. Place decisions before the actions they control.
5. Identify repeated actions and place initialisation, updates and final output appropriately.
6. Trace ordinary cases and relevant limits or alternative paths.
7. Explain the order using dependencies and required behaviour.

A useful justification names the consequence of changing the order. For example: “Initialise the total before the loop so that each addition retains earlier quantities. Initialising it inside the loop would discard the accumulated result.”

## Your turn

!!! question "Your turn — arrange and trace actions"
**A. Arrange a process**

    A request supplies a valid positive quantity. The service must reject it if capacity is insufficient. Otherwise, it must calculate the fee, reduce availability and display acceptance. The process does not include a database.

    Arrange these actions and identify which belong in selection branches:

    - Display acceptance and the fee.
    - Obtain the requested quantity.
    - Reduce availability by the requested quantity.
    - Check whether the quantity is within available places.
    - Calculate the fee at £8 per place.
    - Display rejection if capacity is insufficient.

    State what starting information must be available and explain two dependencies.

    **B. Locate an ordering fault**

    This code should total all supplied quantities and display one final total:

    ```python
    quantities = [4, 2, 3]
    total = 0
    for quantity in quantities:
        total = 0
        total = total + quantity
    print(total)
    ```

    Trace it, state the actual output, identify the misplaced action and correct it.

    **C. Combine actions**

    Trace requests `[2, 4, 1]` using the combined booking example, starting with six places. Record the outcome and remaining places after each request.

    **D. Evaluate alternatives**

    Explain why swapping two independent input assignments may be acceptable, while moving a capacity update before its acceptance check is not acceptable in the worked process.

??? success "Check your answer — ordering activities"
**A. One suitable arrangement**

    Establish current availability and the price, then obtain the requested quantity. Check whether it fits. In the accepted branch, calculate the fee, reduce availability and display acceptance. In the rejected branch, display rejection and leave availability unchanged.

    Quantity and price must be known before calculating the fee. Acceptance must be established before reducing availability. The displayed fee must be calculated before it is shown. Some independent preparation actions can be reordered without changing behaviour.

    **B. Trace and correction**

    The total becomes `4`, then is reset and becomes `2`, then is reset and becomes `3`. The actual output is `3`, whereas the required total is `9`.

    Remove the `total = 0` inside the loop. Retain the initialisation before repetition so earlier quantities remain included.

    **C. Trace**

    | Quantity | Places before | Outcome | Places afterwards |
    |---|---|---|---|
    | 2 | 6 | Accepted | 4 |
    | 4 | 4 | Accepted | 0 |
    | 1 | 0 | Rejected | 0 |

    **D. Alternatives**

    Independent assignments can both finish before an action needs their values. Reducing capacity before checking acceptance changes the state used for the decision and can alter availability for a request that should be rejected. The order must preserve the intended decision and update relationship.

## Check your understanding

1. What roles do sequence, selection and iteration play in a process?
2. What is an action dependency? Give an example.
3. Why does the presence of every required action not guarantee a correct process?
4. Where should an accumulator normally be initialised when it must retain values across a loop?
5. Why check a loop's update position as well as its condition?
6. Can more than one logical order satisfy a requirement? Explain.

??? success "Check your answer — understanding questions" 1. Sequence orders actions; selection controls which actions occur; iteration repeats actions according to a count or condition. 2. An action needs information or state produced earlier; calculating a fee depends on an available quantity and price. 3. Actions can occur too early, in the wrong branch or the wrong number of times, producing an incorrect outcome. 4. Before the loop. Resetting it during each iteration can erase earlier contributions. 5. An update before processing can skip the first intended value; an omitted update can prevent termination. 6. Yes. Independent actions can sometimes be swapped if all dependencies, decisions and required outcomes are preserved.

## Revision checklist

- I can use the handbook's term actions when discussing sequence, selection and iteration.
- I can identify dependencies and justify why one action must precede another.
- I can place decisions before the actions they control.
- I can distinguish actions before, during and after repetition.
- I can trace changing state across decisions and iterations.
- I can identify resets, premature updates, misplaced output and termination faults.
- I can explain when alternative orders are valid.
- I can determine a logical order that meets the stated requirement.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-1-order-of-code.md)

[Revision reference: order of operations](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-2-order-operations.md) · [Related textbook page: Robust code](2-10-robust-code-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.9.1, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.9.1.

The specification establishes scope; the depth guide clarifies analysing processes to determine a correct logical sequence. Actions are discussed using sequence, selection and iteration in line with the handbook terminology. Scenarios, code and questions are original teaching material, not official assessment questions. Booking examples are controlled illustrations rather than complete production booking systems.
