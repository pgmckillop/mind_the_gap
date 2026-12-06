---
title: 2.11.3 Benefits and drawbacks of common algorithms
description: Compare linear search, binary search, bubble sort, insertion sort and merge sort through worked decisions and practice.
---

# 2.11.3 Benefits and drawbacks of common algorithms

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-3-analysis-search-sort.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Searching](2-11-1-searching-learn.md) and [Sorting](2-11-2-sorting-learn.md) if you need to check how an algorithm works.

## What you will learn

You will learn the benefits and drawbacks of **linear search**, **binary search**, **bubble sort**, **insertion sort** and **merge sort**. You will connect each characteristic to the data and task, explaining why an advantage matters and when a limitation becomes important.

This page addresses **2.11.3**. [Comparison metrics](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-4-metrics-compare-algorithms.md), [search suitability](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-6-suitability-search-algorithms.md) and [sort suitability](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-7-suitability-sort-algorithms.md) are developed further in their respective aspects. Big O notation is not required.

## Start with a problem

An activity centre has two tasks:

- Find one participant in an unsorted list of twelve arrivals, preserving arrival order.
- Sort a large batch of booking records into date order for reporting.

A simple algorithm may be sufficient for the first task. The second may justify a more involved algorithm. To explain the difference, consider the work required, preparation, memory and implementation.

!!! note "Reading the comparisons" - A **benefit** is a useful characteristic in a stated situation. - A **drawback** is a limitation or cost that matters to that situation. - **Auxiliary memory** is additional working storage beyond the input collection. - **In-place** describes an implementation that rearranges the collection using little additional storage. - An algorithm’s behaviour depends on its implementation and input. The descriptions below state important assumptions.

## Searching algorithms

### Linear search

Linear search examines values in sequence until it finds a match or reaches the end.

| Characteristic                                                     | Benefit or drawback | Why it matters                                                                                                                      |
| ------------------------------------------------------------------ | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Works on unsorted data                                             | Benefit             | A collection can be searched in its existing order without a sorting stage.                                                         |
| Straightforward sequence of comparisons                            | Benefit             | The implementation is easy to explain, trace and check.                                                                             |
| A typical iterative version uses an index and a few working values | Benefit             | It needs little auxiliary memory.                                                                                                   |
| May inspect every item                                             | Drawback            | An absent target or a match near the end requires a complete traversal. This becomes costly for large collections or many searches. |

A target at the first position is found immediately. This favourable example does not establish that linear search will usually be quick for every workload.

!!! example "Worked example — one lookup in arrival order"
**Requirement:** find identifier 23 in `[18, 7, 23, 4]` while preserving arrival order.

    Linear search inspects 18, 7 and 23, then stops. It uses the list directly and finds the target at index 2.

    **Benefit in context:** no sorting is required and arrival order is preserved.

    **Limitation:** an absent target would require all four values to be checked. With a much larger list and repeated lookups, this repeated traversal could become significant.

### Binary search

Binary search compares the target with a middle value in an ordered candidate interval. Each unsuccessful inspection rules out approximately half the remaining candidates.

| Characteristic                                          | Benefit or drawback             | Why it matters                                                                                                                             |
| ------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Repeatedly reduces the candidate interval               | Benefit                         | Large ordered collections can be searched with relatively few inspected items.                                                             |
| An iterative array version maintains only a few indices | Benefit                         | The search itself needs little auxiliary memory.                                                                                           |
| Requires ordered data                                   | Drawback                        | Unsorted input must first be prepared, and later updates may require order to be maintained.                                               |
| Benefits from efficient access to middle positions      | Condition affecting its benefit | Array-style indexing makes midpoint inspection straightforward. Other structures can add access costs.                                     |
| Requires careful boundary updates                       | Drawback in implementation      | Incorrect updates can miss items or prevent the interval shrinking. It is more involved to implement correctly than a basic linear search. |

!!! example "Worked example — repeated lookups in an ordered directory"
**Requirement:** search an already ordered array of 127 unique identifiers many times.

    A binary search can find a present target within at most seven midpoint inspections. A linear search may need to inspect all 127 items.

    **Benefit in context:** each lookup can rule out large groups of candidates without examining them individually.

    **Limitation:** the comparison assumes that the array is already ordered. If it were unsorted, preparing and maintaining that order would add work. Seven inspections versus 127 does not prove a particular ratio of elapsed execution times.

!!! warning "Common mistake — overlooking preparation"
“Binary search examines fewer items” does not account for sorting an unsorted input. Include preparation when explaining the cost of the complete task.

## Sorting algorithms

### Bubble sort

Bubble sort compares neighbouring values and swaps those in the wrong order. Repeated passes move values towards their final positions.

| Characteristic                                                    | Benefit or drawback               | Why it matters                                                     |
| ----------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------ |
| Simple adjacent comparisons and swaps                             | Benefit                           | It is straightforward to demonstrate and trace for small inputs.   |
| A conventional array implementation rearranges the input in place | Benefit                           | It uses little auxiliary memory.                                   |
| An early-stop version checks whether a pass made any swaps        | Benefit under this implementation | An already ordered input can be recognised after one no-swap pass. |
| Repeated passes and swaps on disordered data                      | Drawback                          | Work grows rapidly as a disordered collection becomes larger.      |

A basic fixed-pass implementation does not gain the same early-stop benefit. State which version you mean.

### Insertion sort

Insertion sort builds a sorted prefix. It retains the next value as a key, shifts larger values right and inserts the key in the resulting gap.

| Characteristic                                            | Benefit or drawback | Why it matters                                                                             |
| --------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------ |
| Compact implementation with little auxiliary storage      | Benefit             | It can be practical where working memory and implementation effort matter.                 |
| Few shifts when values are close to their final positions | Benefit             | Small or nearly ordered collections can be processed efficiently.                          |
| Can insert a new value into an existing ordered sequence  | Benefit             | It suits maintaining a modest ordered collection after additions.                          |
| Many shifts when small keys occur far to the right        | Drawback            | Reverse-ordered input can require substantial movement, especially for a large collection. |

!!! example "Worked example — nearly ordered appointments"
**Input:** `[1, 2, 3, 5, 4]`.

    Insertion sort grows its sorted prefix through 1, 2, 3 and 5. When key 4 is reached, it shifts 5 right once and inserts 4 before it.

    **Result:** `[1, 2, 3, 4, 5]`.

    **Benefit in context:** only one value needs shifting. Comparisons are still required for the earlier keys, so “one shift” does not mean “one operation”.

    **Limitation:** for `[5, 4, 3, 2, 1]`, each new key belongs before the existing prefix. The keys require 1, 2, 3 and 4 shifts, totalling ten.

### Merge sort

Merge sort divides the input into smaller parts, sorts those parts and merges ordered parts into larger ordered collections.

| Characteristic                                              | Benefit or drawback                           | Why it matters                                                                                        |
| ----------------------------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Systematic division and merging                             | Benefit                                       | It generally scales well for larger disordered collections compared with bubble and insertion sort.   |
| Work is less sensitive to initial order than insertion sort | Benefit                                       | Conventional merge sort provides predictable processing across varied input arrangements.             |
| Conventional array/list merging uses temporary storage      | Drawback                                      | Additional memory must be available alongside the input.                                              |
| More involved division and merge logic                      | Drawback                                      | Implementation and testing require greater care. Recursive implementations also use call-stack space. |
| Conventional processing continues on already ordered input  | Limitation compared with an adaptive approach | It still splits and merges, unless the implementation includes a specific optimisation.               |

!!! example "Worked example — a large reporting batch"
**Requirement:** sort a large disordered batch of booking records. Temporary storage is available.

    Merge sort is a reasonable candidate because it organises the work through division and merging. Bubble sort’s repeated neighbouring swaps and insertion sort’s potentially extensive shifts are disadvantages on this workload.

    **Trade-off:** conventional merge sort needs additional working storage and a more involved implementation. Check the actual batch size, memory requirement and measured performance before committing to a production choice.

!!! warning "Common mistake — treating a property as universal"
“Merge sort uses extra memory” describes the conventional array/list implementation taught here. Implementation details matter. Likewise, early stopping in bubble sort must be explicitly implemented.

## Explain the trade-off

A useful explanation connects an algorithm’s characteristic to a consequence for the task.

!!! example "Worked example — improve an explanation"
**Brief statement:** “Insertion sort is good for nearly sorted data.”

    **Developed explanation:** “Most values are already close to their final positions, so insertion sort needs few shifts. This makes it a reasonable option for the small appointment list. If the list becomes large and reverse ordered, many keys must move past the existing prefix, so the amount of shifting increases substantially.”

    The developed explanation identifies the input condition, explains the mechanism and states a relevant limitation.

| Algorithm      | Benefit to recognise                                                 | Drawback to recognise                                                 |
| -------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Linear search  | Works directly on unsorted data with simple logic.                   | May inspect every item for each lookup.                               |
| Binary search  | Eliminates approximately half the candidates after each mismatch.    | Requires ordered data and suitable midpoint access.                   |
| Bubble sort    | Simple in-place approach; an optimised version can stop early.       | Repeated passes and swaps are costly on large disordered inputs.      |
| Insertion sort | Uses little auxiliary memory and few shifts on nearly ordered input. | Can require many shifts on reverse-ordered input.                     |
| Merge sort     | Generally effective for large disordered collections.                | Conventional merging needs temporary storage and more involved logic. |

## Your turn

!!! question "Your turn — explain a benefit and a limitation"
For each situation, select a reasonable algorithm from the five studied. Explain one benefit in context and one limitation or condition that must be checked.

    | Situation | Relevant information |
    |---|---|
    | A | Find one name in twelve unsorted arrivals while retaining arrival order. |
    | B | Perform frequent lookups in a large array already ordered by identifier. |
    | C | Sort twenty appointment times, with only one entry out of place. |
    | D | Sort a large disordered reporting batch with sufficient temporary storage. |

    Then consider **bubble sort** for a tiny demonstration list. Explain its appeal and why this does not establish that it is suitable for a large disordered batch.

    **Produce:** a four-row recommendation table and a short bubble-sort explanation. Use the labels **Choice**, **Benefit in context** and **Limitation**.

??? success "Check your answer — suggested explanations"

| Situation | Choice         | Benefit in context                                                                      | Limitation                                                                       |
| --------- | -------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| A         | Linear search  | Searches the existing unsorted list directly and preserves arrival order.               | May inspect all twelve names, particularly when the target is absent.            |
| B         | Binary search  | Repeated halving reduces the number of inspected candidates in the large ordered array. | Updates must maintain ordering; boundary logic must be correct.                  |
| C         | Insertion sort | A nearly ordered small collection should require relatively few shifts.                 | More disorder or a much larger list can increase the work considerably.          |
| D         | Merge sort     | Division and merging suit the larger disordered workload.                               | Conventional implementation requires additional storage and careful merge logic. |

    Bubble sort is easy to demonstrate through adjacent comparisons and swaps, and uses little auxiliary storage. On large disordered input, repeated passes and swaps create substantial work. A tiny demonstration does not represent that workload.

    Other recommendations need reasons that satisfy the stated requirements. A correct algorithm name alone does not explain its benefits and drawbacks.

## Check your understanding

1. Give one benefit of linear search that does not depend on a target being near the beginning.
2. What preparation cost can be overlooked when discussing binary search?
3. Which bubble-sort implementation can recognise an ordered list after one pass?
4. Why can insertion sort work well on nearly ordered input?
5. What extra storage does conventional merge sort need, and why?
6. Why does “fewer comparisons” not establish an exact reduction in execution time?

??? success "Check your answer — suggested explanations" 1. It can search unsorted data directly without changing its order. A conventional iterative version also uses little auxiliary memory. 2. Sorting an initially unsorted collection and maintaining that order after updates. 3. An early-stop version that records swaps and stops after a complete pass with none. 4. Most values need little movement, so relatively few larger values must shift before each key is inserted. 5. Temporary storage for combining ordered parts into the merged output. A recursive implementation also needs call-stack space. 6. Execution time includes movement, copying, control logic and access costs, and depends on the implementation and environment as well as comparisons.

## Revision checklist

- I can explain benefits and drawbacks of both searching algorithms.
- I can explain benefits and drawbacks of all three sorting algorithms.
- I can connect a benefit to the input and intended task.
- I can distinguish little auxiliary memory from little processing work.
- I can state implementation assumptions, including early stopping and temporary merge storage.
- I can explain a trade-off without claiming that one algorithm is always best.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-3-analysis-search-sort.md)

[Revisit Searching](2-11-1-searching-learn.md) · [Revisit Sorting](2-11-2-sorting-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.3, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF p. 21.

Developed from the shared Topic 2.11 resource. Scenarios, worked examples and questions are original teaching material.
