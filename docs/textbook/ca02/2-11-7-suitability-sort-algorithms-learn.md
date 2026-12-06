---
title: 2.11.7 Suitability of sorting algorithms
description: Make justified choices between bubble sort, insertion sort and merge sort using input size, existing order, memory, time and implementation requirements.
---

# 2.11.7 Suitability of sorting algorithms

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-7-suitability-sort-algorithms.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Sorting](2-11-2-sorting-learn.md), [Benefits and drawbacks](2-11-3-benefits-drawbacks-learn.md), [Comparison metrics](2-11-4-metrics-compare-algorithms-learn.md) and [Best, worst and average cases](2-11-5-best-worst-average-cases-learn.md) when you need supporting explanations.

## What you will learn

You will make justified judgements about the suitability of **bubble sort**, **insertion sort** and **merge sort**, addressing **2.11.7**.

A useful recommendation connects the algorithm's behaviour to the actual task. You will consider input size and arrangement, memory limits, response requirements and implementation complexity. You will also recognise when the order of equal-key records must be preserved.

Big O notation is not required. Explain the work logically and use relevant evidence rather than naming a universally “best” algorithm.

## Start with a problem

An activity centre needs to put two collections into order:

- A list of 20 appointment times that is already almost ordered.
- A batch of 100,000 disordered booking records for an overnight report.

The first task may need only a few values moved. The second needs an approach that handles a large amount of disorder effectively. Choosing the same algorithm for both tasks without considering their conditions could waste processing time or exceed available memory.

## Begin with the requirement

### Explanation

Establish what the application needs before selecting a sort.

| Factor                      | Questions to ask                                                             | Why it affects suitability                                                                                                            |
| --------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Input size                  | Are there a few records or a large batch?                                    | Repeated comparisons and movements become more significant as the collection grows.                                                   |
| Existing order              | Is the collection ordered, nearly ordered, reversed or heavily mixed?        | Some sorts can take advantage of existing order more directly than others.                                                            |
| Sorting key                 | Which field establishes the order, and is the order ascending or descending? | Correct output depends on a clear, consistent comparison rule.                                                                        |
| Memory allowance            | How much additional working storage is available?                            | Conventional array-based merge sort needs temporary merge storage; in-place bubble and insertion sorts need little auxiliary storage. |
| Time requirement            | Is this interactive work or a scheduled batch?                               | The acceptable delay differs, but both tasks still need feasible processing times.                                                    |
| Updates                     | Is a sorted collection receiving occasional new records?                     | Inserting a new record into the correct position may be more appropriate than repeatedly sorting the whole collection.                |
| Equal-key records           | Must their existing relative order be retained?                              | The implementation must preserve that order when required.                                                                            |
| Development and maintenance | How involved is the implementation, and how will it be tested?               | A more complex implementation adds development, testing and maintenance effort.                                                       |

The **sorting key** is the value used to order records, such as appointment time or booking date. Move the complete record with its key so that associated fields remain together.

!!! warning "Common mistake — sorting just the key field"
Rearranging times separately from their associated names would corrupt the relationship between the fields. Sort whole records according to the chosen key.

## Insertion sort for small or nearly ordered collections

### Explanation

Insertion sort builds an ordered prefix, inserting each next key into its correct position. It shifts preceding values only when they are larger than the key in the ascending version considered here.

For small or nearly ordered collections, this can mean little movement. It also uses little auxiliary memory in a conventional in-place implementation. These characteristics can make it a sensible choice when a short collection needs occasional adjustment.

Its limitation is that a key may have to move past many earlier values. Large, heavily disordered or reverse-ordered input can cause many shifts.

!!! example "Worked example — adjusting an appointment list"
A list of 20 appointment times is almost ordered, with one misplaced entry. The following shorter list illustrates the same principle:

    ```text
    [09:00, 09:30, 10:00, 11:00, 10:30]
    ```

    Insertion sort processes the first four values without shifting them. For the final key, `10:30`:

    1. Compare `11:00` with `10:30`; shift `11:00` right.
    2. Compare `10:00` with `10:30`; no further shift is needed.
    3. Place the saved key after `10:00`.

    ```text
    [09:00, 09:30, 10:00, 10:30, 11:00]
    ```

    **Recommendation:** insertion sort is reasonable for the small, nearly ordered appointment list.

    **Reasoning:** only misplaced values require shifts, and the implementation needs little additional storage. In this illustration, the full sort makes five value comparisons and one shift, excluding index checks and final key placements.

    **Alternative:** conventional merge sort would still divide and merge this input. Its additional processing and temporary storage offer less justification for this small task.

    **Limitation:** one misplaced entry could still need to move across much of the collection. “Nearly ordered” does not promise that every correction requires only one shift.

!!! note "Maintaining an already sorted list"
If a new record arrives and all existing records are known to be sorted, the application can locate the new record's position and shift later records to make room. This uses insertion reasoning without needing to run a complete insertion sort over every existing record again.

## Merge sort for large disordered batches

### Explanation

Conventional merge sort divides the input, sorts the smaller parts and merges them. It avoids the repeated adjacent swapping of bubble sort and the potentially extensive shifting of insertion sort on large disordered inputs.

Its division and merging provide a more predictable pattern of processing across different arrangements. Exact comparison totals still vary with the distribution of values. Conventional array-based implementations need temporary merge storage, and recursive implementations also use a call stack.

!!! example "Worked example — an overnight reporting batch"
The activity centre must sort **100,000 disordered records** by booking date. Temporary storage is available, and the report has a defined overnight completion deadline.

    **Recommendation:** merge sort is a strong candidate, subject to checking the chosen implementation against the time and memory requirements.

    **Reasoning:** dividing and merging handles a large disordered batch without repeatedly moving values one adjacent position at a time. Existing order cannot be relied on, so insertion sort's advantage on nearly ordered input is less relevant.

    **Alternative:** bubble sort can require many comparisons and swaps. Insertion sort uses little auxiliary memory, but may shift many values for each inserted key.

    **Limitation:** the merge implementation's temporary storage must fit the available memory. A suitable algorithmic pattern does not by itself prove that a particular implementation meets the deadline.

!!! warning "Common mistake — merge sort is always the fastest"
The result depends on input size, arrangement, implementation and environment. A small nearly ordered collection may suit insertion sort. Measure representative workloads when time and memory limits matter.

## Bubble sort for tiny inputs and demonstrations

### Explanation

Bubble sort's adjacent comparisons and swaps are easy to trace. It can therefore be suitable when the task is to demonstrate sorting behaviour or when a tiny collection makes its processing cost acceptable.

A version with a no-swap stopping rule can finish after one pass over an already ordered collection. That benefit depends on the implementation. For large disordered input, repeated passes and swaps generally make bubble sort a weak choice compared with merge sort when adequate working storage is available.

!!! example "Worked example — choosing for a teaching demonstration"
A class needs to demonstrate how adjacent comparisons move values into order. There are only four numbered cards, and learners must record every comparison and swap.

    **Recommendation:** bubble sort is suitable for this demonstration.

    **Reasoning:** each local comparison and exchange is visible, and the tiny input makes a complete trace manageable.

    **Alternative:** insertion sort is also traceable, but uses a saved key and shifts. Merge sort introduces division and merging, which do not match the demonstration's focus.

    **Limitation:** suitability for teaching a process does not establish suitability for a production system sorting a large batch.

## Balance time and memory

### Explanation

A memory constraint can favour an in-place algorithm, but that algorithm must also complete the task within the permitted time. Conversely, a quick implementation is unsuitable if its storage requirement exceeds the available memory.

!!! example "Worked example — neither implementation meets both limits"
These are **illustrative supplied measurements**, not measured benchmark results. Both implementations correctly sort the same large input, and the memory column records peak auxiliary storage.

    | Implementation | Execution time | Peak auxiliary memory |
    |---|---|---|
    | In-place insertion sort | 28 seconds | 8 KB |
    | Conventional merge sort | 4 seconds | 8 MB |

    The task must finish within **10 seconds** and has an auxiliary-memory allowance of **2 MB**.

    - Insertion sort meets the memory allowance but misses the deadline.
    - Merge sort meets the deadline but exceeds the memory allowance.
    - **Neither supplied implementation meets both requirements.**

    Further investigation is needed into implementation changes, available resources or the processing approach. Choosing insertion sort solely because it fits memory would leave the time requirement unmet. Choosing merge sort solely because it finishes quickly would leave the memory requirement unmet.

Compare equivalent fresh inputs, define the measurement boundary and repeat timings where appropriate. See [Comparison metrics](2-11-4-metrics-compare-algorithms-learn.md) for guidance on fair comparisons.

## When equal-key order matters

### Explanation

Sometimes several records have the same sorting key. A **stable sort** preserves the original relative order of records with equal keys. This is a property of the implementation, not another named sorting algorithm to learn.

For example, appointments may already be in booking order. When sorting by appointment time, the centre may require bookings for the same time to remain in their original sequence.

!!! example "Worked example — preserving equal-key order"
The original records are:

    | Original position | Name | Appointment time |
    |---|---|---|
    | 1 | Asha | 10:00 |
    | 2 | Ben | 09:30 |
    | 3 | Chloe | 10:00 |

    A stable ascending sort by time produces:

    | New position | Name | Appointment time |
    |---|---|---|
    | 1 | Ben | 09:30 |
    | 2 | Asha | 10:00 |
    | 3 | Chloe | 10:00 |

    Asha remains before Chloe because their keys are equal and that was their original relative order. Swapping them would still put the times in ascending order, but would fail the additional stability requirement.

The familiar algorithms can preserve this order with suitable comparison rules:

| Algorithm      | Rule that preserves equal-key order in the conventional version                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Bubble sort    | Swap adjacent records only when the left key is strictly greater than the right key. Do not swap equal neighbours.                    |
| Insertion sort | Shift preceding records only when their keys are strictly greater than the saved key. Do not move equal-key records past one another. |
| Merge sort     | When keys are equal during merging, take the record from the left half first.                                                         |

!!! warning "Common mistake — sorted output meets every requirement"
Correct key order is necessary, but the task may also require preserved equal-key order, complete records and acceptable time and memory use. Test each requirement explicitly.

## Build a justified recommendation

Use this sequence to turn a choice into a reasoned judgement:

1. **Identify the conditions:** input size, arrangement and relevant constraints.
2. **Recommend an algorithm:** connect its behaviour to those conditions.
3. **Compare an alternative:** explain why it is less suitable in this case.
4. **State a limitation or check:** identify what needs verification before use.

!!! example "Worked example — a developed recommendation"
“Insertion sort is suitable for the 20 nearly ordered appointment records because only misplaced values need shifting and it uses little auxiliary memory. Conventional merge sort would add division, merging and temporary storage for a small collection. If the list becomes large and heavily disordered, insertion sort may require many shifts, so the choice should be reviewed using representative time measurements.”

## Your turn

!!! question "Your turn — choose and justify a sort"
For each situation, recommend an algorithm from **bubble sort**, **insertion sort** and **merge sort**. Explain the benefit, compare an alternative and state a limitation or check.

    **A. Small adjustment:** 30 records are nearly ordered by start time. Two recently added records are out of position. Little auxiliary memory is available.

    **B. Large batch:** 200,000 records arrive in mixed order. The application has sufficient temporary storage and must produce a sorted report within a tested batch window.

    **C. Visible demonstration:** learners must trace adjacent comparisons and swaps using five cards.

    **D. Conflicting constraints:** the only tested insertion-sort implementation meets the memory limit but misses the deadline. The only tested merge-sort implementation meets the deadline but exceeds memory. Can either be recommended as meeting the requirements?

    **E. Equal-key records:** Asha and Chloe have equal appointment times, with Asha originally before Chloe. An implementation returns Chloe before Asha. Has it met a requirement to preserve equal-key order? What implementation rules would help?

??? success "Check your answer — choose and justify a sort"
**A. Small adjustment:** insertion sort is reasonable. It uses little auxiliary memory and can correct the misplaced records by shifting larger preceding values. Conventional merge sort adds temporary storage and processing that may not be justified here. Check how far the misplaced records must move and confirm that the response time remains acceptable.

    **B. Large batch:** merge sort is a strong candidate. Division and merging suit a large disordered input, while bubble sort can require many repeated passes and swaps. Insertion sort may require extensive shifting. Verify peak auxiliary storage and completion time using representative records and the intended implementation.

    **C. Visible demonstration:** bubble sort matches the teaching requirement because adjacent comparisons and swaps are easy to observe. Insertion sort demonstrates a different movement process, while merge sort focuses on splitting and merging. This choice does not justify using bubble sort for large production batches.

    **D. Conflicting constraints:** neither tested implementation meets both limits. Report the unmet requirements and investigate changes rather than claiming either is fully suitable.

    **E. Equal-key records:** no. The output may be ordered by time, but it fails stability. Preserve equal-key order by avoiding equal-neighbour swaps in bubble sort, shifting only strictly larger keys in insertion sort, or taking the left record first on equal keys in merge sort.

## Check your understanding

1. Why is insertion sort often suitable for a small nearly ordered collection?
2. Why is merge sort often a stronger candidate than bubble sort for a large disordered batch?
3. When might bubble sort be a justified choice?
4. Why does low auxiliary-memory use not establish that an algorithm is suitable?
5. What does stability mean when sorting records?
6. What should a developed recommendation include beyond the algorithm's name?

??? success "Check your answer — understanding questions" 1. It shifts values that need repositioning, so little disorder can mean little movement. A conventional in-place implementation also uses little auxiliary storage. 2. It divides and merges the data, avoiding extensive repeated adjacent swapping. Temporary storage and actual completion time still need checking. 3. For a tiny input where its cost is acceptable, or a demonstration specifically focused on adjacent comparisons and swaps. 4. It may still take too long or fail another requirement. Suitability must address all relevant constraints. 5. Records with equal sorting keys retain their original relative order. 6. The task conditions, a reason linking behaviour to those conditions, comparison with an alternative, and a relevant limitation or validation check.

## Revision checklist

- I can connect input size and arrangement to a sorting recommendation.
- I can explain why insertion sort suits many small, nearly ordered collections.
- I can explain why bubble sort is generally weak for large disordered batches.
- I can identify a suitable context for a bubble-sort demonstration.
- I can explain merge sort's benefits and temporary-storage requirement.
- I can evaluate time and memory constraints together.
- I can explain stability and identify comparison rules that preserve it.
- I can compare a plausible alternative and state a limitation.
- I can recognise when available evidence does not establish a feasible choice.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-7-suitability-sort-algorithms.md)

[Revisit Search suitability](2-11-6-suitability-search-algorithms-learn.md) · [Revisit Sorting](2-11-2-sorting-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.7, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF pp. 21–22.

Developed from the shared Topic 2.11 resource. Scenarios, worked examples and questions are original teaching material. Timing and memory figures are illustrative supplied teaching examples, not measured benchmark results. Stability explains a possible application requirement; it does not introduce an additional named algorithm.
