---
title: 2.9.4 Order of actions
description: Arrange sequence, selection and iteration to use execution time and memory efficiently while preserving required behaviour.
---

# 2.9.4 Order of actions

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-4-determine-order.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    This page uses **actions** for sequence, selection and iteration. Revisit [Logical order of actions](2-9-1-logical-order-of-actions-learn.md) for correctness and [Selection of data structures](2-9-3-selection-of-data-structures-learn.md) for the effect of storage choices.

## What you will learn

You will determine the order of actions to support:

- **Efficiency of execution time**.
- **Efficient use of memory**.

This addresses **2.9.4**. You will analyse where actions occur, which decisions control them and how often they repeat. You will explain improvements without changing the required output, order or effects of the process.

## Start with a problem

A reporting program visits 1,000 booking records. Inside its loop, it recalculates the same fixed fee rate for every record, formats records that will later be rejected, and stores all accepted fees even though it needs only their total.

The program may produce a correct answer, yet perform unnecessary work and retain unnecessary intermediate data. Rearranging its actions can improve efficiency—but only if the new arrangement still meets the requirements.

## Correctness is the starting point

### Explanation

In **2.9.1**, the question is whether the logical order produces the required behaviour. In **2.9.4**, compare valid arrangements and determine how they use processing time and memory.

An apparent saving is not an improvement if it skips required records, changes which customer is served first or reports a booking as successful before saving it.

| Action    | Efficiency question                                                                  |
| --------- | ------------------------------------------------------------------------------------ |
| Sequence  | Can a calculation or preparation step be performed once before its result is reused? |
| Selection | Can a decision prevent work whose result is not needed?                              |
| Iteration | Does the process repeat only the required actions and stop at the appropriate point? |

An action may change data, display output or call another service. These **effects** matter when deciding whether moving or omitting it preserves behaviour.

!!! warning "Common mistake — fewer lines means less work"
A short expression can still execute many operations or build a large collection. Examine the actions performed, how often they run and what they retain.

## Sequence: prepare an unchanged value once

### Explanation

If a calculation gives the same required result throughout a loop, computing it before iteration can avoid repetition. The result must depend only on values that remain unchanged, and moving it must not alter required effects.

!!! example "Worked example — calculate the effective rate before iteration"
Requirement: charge each booking quantity using a fixed rate of 800 pence with a 10% discount. The rate and discount remain unchanged for the complete batch. All quantities are valid integers.

    Repeated preparation:

    ```python
    def fees_repeated(quantities):
        fees = []
        for quantity in quantities:
            effective_rate = 800 * (100 - 10) // 100
            fees.append(quantity * effective_rate)
        return fees
    ```

    Prepare once:

    ```python
    def fees_prepared(quantities):
        effective_rate = 800 * (100 - 10) // 100
        fees = []
        for quantity in quantities:
            fees.append(quantity * effective_rate)
        return fees
    ```

    Both return `[1440, 2160, 720]` for quantities `[2, 3, 1]`. These are fees in pence using an effective rate of 720 pence.

    | Input size | Rate calculations in repeated version | Rate calculations in prepared version |
    |---|---|---|
    | 3 quantities | 3 | 1 |
    | 1,000 quantities | 1,000 | 1 |

    The second version avoids 999 repeated rate calculations for 1,000 quantities. This does not prove an exact execution-time saving: iteration, multiplication and list construction still occur.

    For empty input, the first version performs no rate calculation and the second performs one. The moved calculation is harmless here, but this illustrates why the expected workload matters.

Do not move a per-record discount calculation out of the loop if each customer has a different discount. A result that changes between records is not an unchanged preparation value.

## Selection: reject unnecessary work before performing it

### Explanation

If only confirmed bookings belong in a report, check confirmation before formatting each report line. Producing a line and then discarding it performs work that was not needed for the result.

!!! example "Worked example — select before formatting"
`python
    def report_lines(bookings):
        lines = []
        for booking in bookings:
            if booking["confirmed"]:
                line = f'{booking["id"]}: {booking["quantity"]} places'
                lines.append(line)
        return lines
    `

    Compare two arrangements for 1,000 records, of which 200 are confirmed:

    | Arrangement | Confirmation checks | Report-line constructions |
    |---|---|---|
    | Format every record, then keep confirmed lines | 1,000 | 1,000 |
    | Check confirmation, then format accepted records | 1,000 | 200 |

    The second arrangement avoids 800 unnecessary line constructions. It preserves the order of confirmed records as they occur in the input.

    This change assumes formatting rejected records has no required effect. If every record must be checked or logged for another reason, retain those necessary actions separately.

### Order conditions carefully

Python's `and` stops evaluating conditions once a false condition determines the result. Its `or` stops once a true condition determines the result. This is **short-circuit evaluation**.

A condition can therefore prevent an unnecessary or unsafe later operation. Do not assume that other languages use identical operators or evaluation rules.

!!! example "Worked example — check empty input before division"
`python
    def above_threshold(values, threshold):
        return len(values) > 0 and sum(values) / len(values) > threshold
    `

    For an empty list, the first condition is false, so Python does not perform the division. For `[10, 20]` with threshold `12`, the function returns `True`.

    Reversing the conditions would attempt division before establishing that the list is non-empty. The original order therefore supports both error avoidance and skipping unnecessary work.

    This example assumes suitable numeric values and no changes to the collection during evaluation.

Where independent checks can safely be reordered, a cheap check that often rejects an item may prevent an expensive later check. However, the best order depends on both the cost and the likelihood of each outcome. If conditions have required side effects, changing their order can change behaviour.

## Iteration: stop when the required answer is known

### Explanation

A search for the first matching item can stop when it finds that item. Continuing through the remaining records adds work without changing the required answer.

!!! example "Worked example — first matching booking"
`python
    def first_booking(bookings, target_id):
        for booking in bookings:
            if booking["id"] == target_id:
                return booking
        return None
    `

    | Situation in a list of 100 records | Records inspected |
    |---|---|
    | First record matches | 1 |
    | Tenth record is the first match | 10 |
    | No record matches | 100 |

    Returning inside the matching branch stops the function. Returning `None` belongs after the loop, once all possible matches have been checked.

    Early stopping is appropriate because the requirement asks for the **first match**. A task requiring all matches, a total or checks on every record cannot stop for the same reason.

!!! warning "Common mistake — every early exit is an efficiency improvement"
Returning after examining only the first non-match would skip later possible matches. The action may reduce work but fail the requirement.

## Memory: accumulate a result as records are processed

### Explanation

When only a total is needed, storing every intermediate fee can be unnecessary. A running accumulator can combine calculation and summing within one loop.

!!! example "Worked example — avoid retaining a list of intermediate fees"
Requirement: return the total fee for all supplied quantities at £8 per place. Individual fees are not needed afterwards.

    Store intermediate results:

    ```python
    def total_with_list(quantities):
        fees = []
        for quantity in quantities:
            fees.append(quantity * 8)
        return sum(fees)
    ```

    Accumulate during processing:

    ```python
    def total_running(quantities):
        total = 0
        for quantity in quantities:
            total += quantity * 8
        return total
    ```

    Both return `48` for `[2, 3, 1]` and `0` for an empty list.

    The first arrangement retains an intermediate fee for each quantity, then makes a separate pass through that fee list to sum it. The second updates one running total and avoids that intermediate list and its later traversal.

    This comparison concerns **additional working storage** beyond the supplied input. The input collection still exists. The accumulator also occupies memory, and its exact representation can change as its value grows; it is not literally memory-free.

If later requirements need individual fees, removing them may force recalculation or lose required information. The appropriate arrangement depends on the complete task.

## Combine compatible work without losing required order

### Explanation

If a process first calculates all fees and then totals them, the actions can often be combined into one pass as above. Other processes genuinely need earlier work to finish before later processing begins.

For example, a report requiring sorted output may need the complete set arranged before display. Displaying each record immediately could reduce temporary storage but produce the wrong order. Similarly, an application may need to validate a whole batch before making any changes; updating each item as soon as it passes would change its failure behaviour.

| Possible change                                   | Potential saving                                     | Condition to establish                                                              |
| ------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Move unchanged preparation before a loop          | Fewer repeated calculations                          | Inputs and required effects do not change across iterations.                        |
| Select before formatting                          | Avoid work for rejected records                      | Discarded formatting has no required effect.                                        |
| Stop at the first match                           | Avoid scanning the remainder                         | Only the first match is required.                                                   |
| Accumulate instead of storing intermediate values | Less retained working data and no later summing pass | Individual intermediate results are not needed later.                               |
| Process records one at a time                     | Reduce retained temporary records                    | No requirement depends on collecting, sorting or validating the entire batch first. |

## Evaluate the trade-off

Fewer operations can suggest an improvement, but operation counts are not exact time measurements. Different arrangements may involve different interpreter overheads, allocation costs or input/output delays.

For a significant decision:

1. Establish that both versions meet the same requirements.
2. Compare representative input sizes and arrangements.
3. State which repeated actions or retained values change.
4. Measure relevant time and memory under comparable conditions if needed.
5. Include any new preparation or repeated work in the comparison.

Do not invent a timing percentage from a reduced count of one operation. Removing 80% of formatting calls does not establish that the whole application becomes 80% faster.

## Your turn

!!! question "Your turn — rearrange for efficiency"
**A. Repeated preparation**

    A loop recalculates an unchanged conversion factor for each of 500 records. Where could the calculation move? How many calculations would then be avoided? State a condition that makes the change valid.

    **B. Selection and formatting**

    Of 800 records, 120 are required in a report. A process formats every record before checking whether to include it. Propose a better order and state how many formatting operations it avoids. Explain why this is not an exact timing claim.

    **C. Working memory**

    A function builds a list containing each booking's fee and then returns only their total. Write a version using a running total. Check quantities `[1, 4, 2]` at £8 per place and an empty list. Explain what storage is avoided and what storage remains.

    **D. Preserve the requirement**

    A developer changes a first-match search so that it returns `None` immediately after the first non-match. Another developer displays records as they arrive even though the report must be sorted by date. Explain why these apparent savings are invalid.

??? success "Check your answer — efficient ordering"
**A. Preparation:** move the calculation before the loop if it is safe and its result is unchanged. It runs once instead of 500 times, avoiding 499 calculations for that batch. Do not make the change if each record requires a different factor or each calculation has a required effect.

    **B. Selection:** check whether the record is required before formatting it. Format 120 records rather than 800, avoiding 680 constructions. The overall runtime also includes checks, iteration, output and other work, so the count does not determine an exact time saving.

    **C. Running total:**

    ```python
    def total_fee(quantities):
        total = 0
        for quantity in quantities:
            total += quantity * 8
        return total
    ```

    Expected results are `56` for `[1, 4, 2]` and `0` for `[]`. The intermediate fee list is avoided. The input, current quantity, accumulator and other execution state still occupy memory. This arrangement assumes individual fees are not required later.

    **D. Invalid changes:** a later record may be the first match, so absence cannot be concluded after one non-match. Displaying immediately can violate the required date order. Both changes reduce some work by dropping required behaviour and therefore are not valid improvements.

## Check your understanding

1. How does 2.9.4 differ in emphasis from logical correctness in 2.9.1?
2. When can a calculation safely move before a loop?
3. Why can selection before formatting save processing work?
4. What requirement justifies stopping at a first match?
5. How can a running total reduce auxiliary storage?
6. Why should effects as well as final values be considered before reordering actions?

??? success "Check your answer — understanding questions" 1. It evaluates ordering for execution-time and memory efficiency, while preserving the required correct behaviour. 2. When its required result remains unchanged and moving it does not alter necessary effects, errors or other behaviour. 3. Rejected records need not have output constructed when that construction serves no other required purpose. 4. The task needs only the first match, rather than every match or processing of the complete collection. 5. It combines values during processing rather than retaining a separate collection of intermediate results. 6. Actions may update records, display output or call services. Reordering or omitting them can change the process even if one returned value is unchanged.

## Revision checklist

- I can use sequence, selection and iteration to explain action ordering.
- I can distinguish an efficiency improvement from a change that breaks correctness.
- I can identify unchanged preparation performed unnecessarily inside a loop.
- I can place decisions to prevent unnecessary work where this is safe.
- I can identify valid and invalid early stopping.
- I can replace unnecessary intermediate storage with accumulation when appropriate.
- I can state which input and working storage remains.
- I can consider side effects and whole-process requirements before moving actions.
- I can justify savings without claiming unsupported exact timing results.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-4-determine-order.md)

[Revisit Logical order of actions](2-9-1-logical-order-of-actions-learn.md) · [Revisit Selection of data structures](2-9-3-selection-of-data-structures-learn.md) · [Revision reference: naming conventions](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-5-conventions.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.9.4, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.9.4.

The specification establishes scope: ordering actions for efficient execution time and memory use. Sequence, selection and iteration provide the action terminology used in this page. Scenarios, code and questions are original teaching material, not official assessment questions. Counts describe the stated procedures; no benchmark timings or exact memory totals are claimed.
