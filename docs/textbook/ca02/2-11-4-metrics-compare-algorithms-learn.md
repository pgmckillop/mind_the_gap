---
title: 2.11.4 Metrics to compare algorithms
description: Explain memory space, execution time and comparison counts, and use them to make fair comparisons between algorithms.
---

# 2.11.4 Metrics to compare algorithms

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-4-metrics-compare-algorithms.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Searching](2-11-1-searching-learn.md), [Sorting](2-11-2-sorting-learn.md) or [Benefits and drawbacks](2-11-3-benefits-drawbacks-learn.md) when you need to check an algorithm's behaviour.

## What you will learn

You will explain and apply the three comparison metrics in **2.11.4**:

- **Memory space**: the storage an algorithm needs.
- **Execution time**: how long an implementation takes to complete a task under stated conditions.
- **Number of comparisons**: how often specified values are compared during execution.

You will also learn to distinguish comparisons from swaps and shifts, and to recognise conditions needed for a fair comparison. Big O notation is not required.

## Start with a problem

Two implementations complete the same task correctly. Implementation A takes longer but needs less additional memory. Implementation B finishes sooner but needs more memory than the device has available.

Which should be used? A claim such as “B is faster” provides only part of the information. A useful comparison states **what was measured**, **under which conditions**, and **which requirements must be met**.

## Memory space

### Explanation

**Memory space** describes the storage required while an algorithm runs. Be clear about the boundary of the measurement.

| Kind of storage   | Examples                                                               | Why it matters                                                                                       |
| ----------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Input storage     | The list of values to search or sort                                   | Larger collections usually occupy more storage.                                                      |
| Auxiliary storage | Indices, a saved key, temporary merge lists and active recursive calls | Two algorithms processing the same input may require different amounts of additional working memory. |

**Auxiliary memory** means storage beyond the input itself. A comparison of auxiliary memory must use that definition consistently for every implementation. If a measurement includes the input, state that instead.

A typical iterative linear or binary search uses a small number of working variables. Conventional in-place bubble and insertion sorts also use little additional storage. A conventional array-based merge sort uses temporary storage while merging, and a recursive implementation also has a call stack. Exact memory use depends on the implementation and how values are represented.

!!! warning "Common mistake — little memory means little work"
An algorithm can use little auxiliary memory while carrying out many comparisons or movements. Memory use and processing work describe different properties.

!!! example "Worked example — a memory limit changes the decision"
These are **illustrative supplied measurements**, not results from a benchmark performed for this page. Both implementations complete the same workload correctly.

    | Implementation | Execution time | Peak auxiliary memory |
    |---|---|---|
    | A | 8 ms | 20 KB |
    | B | 5 ms | 80 KB |

    The device permits at most **40 KB of auxiliary memory** for this task.

    - A meets the limit because 20 KB is within the allowance.
    - B exceeds the limit because it requires 80 KB.
    - A is the feasible choice from these two, provided 8 ms also meets the timing requirement.

    The lower execution time does not make B suitable for this device. These results also do not establish how either implementation behaves on other inputs.

## Execution time

### Explanation

**Execution time** measures the elapsed time taken by a defined operation. Report a unit, such as milliseconds, and define the work included in the timed interval.

Timing depends on more than the algorithm's name.

| Factor                            | Possible effect on a measurement                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------------- |
| Input size                        | More values can require more processing.                                                    |
| Input arrangement and target      | An ordered list, a reversed list and an early successful search can require different work. |
| Implementation                    | Early stopping, data structures and programming choices change the operations performed.    |
| Hardware and software environment | Processor, available memory and runtime affect elapsed time.                                |
| Other system activity             | Competing work can make repeated measurements vary.                                         |
| Measurement boundary              | Including copying, sorting or output changes what the reported time represents.             |

For very short tasks, a single measurement may be too small or variable to support a useful conclusion. Repeat measurements and report a suitable summary, such as the median. Keep the setup consistent and retain enough information to explain the result.

!!! example "Worked example — repeated timing measurements"
Two implementations are tested on equivalent fresh input in the same environment. The following times are **illustrative**.

    | Run | A (ms) | B (ms) |
    |---|---|---|
    | 1 | 8 | 5 |
    | 2 | 9 | 6 |
    | 3 | 8 | 5 |
    | 4 | 10 | 7 |
    | 5 | 8 | 5 |

    In ascending order, A's times are `8, 8, 8, 9, 10`, giving a **median of 8 ms**. B's are `5, 5, 5, 6, 7`, giving a **median of 5 ms**.

    B has a lower median time **for this tested workload and environment**. That conclusion does not establish that B is always faster, or that it meets the memory limit in the previous example.

!!! warning "Common mistake — timing different tasks"
Timing linear search on an unsorted list against binary search on an already sorted list omits binary search's preparation cost. This can be appropriate when the data is already maintained in order, but the assumption must be stated. If the application must first sort the data, report that cost separately or include it in the complete task measurement.

## Number of comparisons

### Explanation

A **comparison count** records how often a specified kind of comparison takes place. It is a count of operations, not a time measurement.

Before tracing an algorithm, state your convention. On this page:

| Task      | What we count                                                                                   | What we exclude from this count                                                       |
| --------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Searching | One inspection comparing the target with one selected data item                                 | Loop-bound tests and separate equality or ordering expressions within that inspection |
| Sorting   | Each comparison between data values, such as adjacent values or a key and a sorted-prefix value | Index checks, loop-bound tests, swaps, shifts and copying                             |

A search inspection may involve more than one conditional expression in actual code. Counting each expression would be a different valid convention, but its totals must not be mixed with inspection counts.

### Searching example

!!! example "Worked example — comparing search inspections"
Search for `23` in the ordered list below. Indices begin at zero. Binary search uses inclusive lower and upper bounds and selects the lower midpoint when the interval has an even number of values.

    ```text
    Values:  [4, 7, 11, 18, 23, 31, 42]
    Indices:  0  1   2   3   4   5   6
    ```

    | Algorithm | Values inspected in order | Inspections |
    |---|---|---|
    | Linear search, starting at index 0 | `4, 7, 11, 18, 23` | 5 |
    | Binary search | `18, 31, 23` | 3 |

    Both find the target at index `4`. Binary search uses fewer inspections for this input and target. The counts do not prove an exact ratio between execution times: the implementations also perform other operations.

### Sorting example

!!! example "Worked example — comparisons are different from swaps"
Apply ascending bubble sort to `[3, 1, 2]`. After each pass, reduce the upper boundary because the largest remaining value has reached its final position. Stop after a pass with no swaps.

    | Pass | Values compared | Action | List afterwards |
    |---|---|---|---|
    | 1 | `3` and `1` | Swap | `[1, 3, 2]` |
    | 1 | `3` and `2` | Swap | `[1, 2, 3]` |
    | 2 | `1` and `2` | No swap | `[1, 2, 3]` |

    **Total: three value comparisons and two swaps.** The second pass has no swaps, so the algorithm stops. A comparison happens even when no movement is needed.

!!! example "Worked example — equal counts do not establish equal times"
For the already ordered input `[1, 2, 3, 4]`:

    | Implementation | Value comparisons | Movements |
    |---|---|---|
    | Bubble sort with a no-swap early-stop check | 3 adjacent comparisons in its first pass | 0 swaps |
    | Insertion sort, comparing each key with the preceding prefix value | 3 key-to-prefix comparisons | 0 shifts |

    Both make three value comparisons and use little auxiliary storage. They still execute different instructions. Equal comparison counts alone do not prove equal execution times.

!!! warning "Common mistake — fewer comparisons means proportionally less time"
An implementation can make fewer comparisons but spend time moving or copying data, managing temporary storage or calculating positions. Use comparison counts to explain work, and timing measurements to support claims about elapsed time.

## Making a fair comparison

Use the following questions when designing or evaluating a comparison.

| Check                      | What to establish                                                                                                          |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Same task                  | Both implementations meet the same correctness requirements.                                                               |
| Equivalent input           | Use the same values, size, arrangement and search target where applicable.                                                 |
| Fresh sorting input        | Give each sort a fresh copy of the original list. Do not give a later algorithm the list already sorted by an earlier one. |
| Same environment           | Keep hardware and software conditions as consistent as practical.                                                          |
| Clear measurement boundary | State whether preparation, copying and output are included. Apply the same boundary consistently.                          |
| Defined counting rules     | Count the same kind of operation for each implementation.                                                                  |
| Repeated timings           | Repeat runs and report a suitable summary rather than selecting one favourable result.                                     |
| Relevant constraints       | Consider memory and time limits alongside comparison counts.                                                               |

If you exclude copying from a timing measurement, prepare equivalent copies before starting the timer. If you measure the whole application task, include required preparation consistently and explain what the result covers.

## Your turn

!!! question "Your turn — use the metrics"
**A. Trace and count**

    Apply ascending bubble sort to `[4, 1, 3, 2]`. Use the shrinking upper boundary and no-swap early-stop rule from the worked example.

    1. Record the list after each complete pass.
    2. Count value comparisons and swaps separately.
    3. Explain why these totals need not be equal.

    **B. Make a constrained decision**

    The following are illustrative results for the same task:

    | Implementation | Median execution time | Peak auxiliary memory |
    |---|---|---|
    | X | 12 ms | 24 KB |
    | Y | 7 ms | 96 KB |

    The application requires a result within **15 ms** and allows at most **32 KB of auxiliary memory**. Which implementation meets both requirements? Justify your answer using both metrics.

    **C. Improve an experiment**

    A student sorts a list with bubble sort, then passes that same list to insertion sort. Each is timed once. The student concludes that insertion sort is always faster.

    Identify three changes that would improve the comparison, and explain why the conclusion is too broad.

??? success "Check your answer — use the metrics"
**A. Trace and count**

    | Pass | List after the pass | Value comparisons | Swaps |
    |---|---|---|---|
    | 1 | `[1, 3, 2, 4]` | 3 | 3 |
    | 2 | `[1, 2, 3, 4]` | 2 | 1 |
    | 3 | `[1, 2, 3, 4]` | 1 | 0 |
    | **Total** | | **6** | **4** |

    The third pass confirms that no swaps are needed. Some comparisons leave values in place, so there are more comparisons than swaps.

    **B. Make a constrained decision**

    X meets both requirements: `12 ms` is within `15 ms`, and `24 KB` is within `32 KB`. Y meets the time requirement but exceeds the memory allowance. X is suitable under these supplied measurements; further testing would be needed to establish reliability across the application's expected workloads.

    **C. Improve an experiment**

    - Give both algorithms fresh copies of the same original list; the second algorithm otherwise receives already ordered input.
    - Repeat the timings and report a suitable summary; a single run can be affected by variation.
    - Test a range of relevant sizes and arrangements; one input does not represent every workload.

    Keep the environment and timing boundary consistent as well. The evidence could support a conclusion about the tested conditions, but cannot establish that insertion sort is always faster.

## Check your understanding

1. What is the difference between input storage and auxiliary storage?
2. Why must a timing result include a unit and a description of the timed task?
3. Why should sorting algorithms receive fresh copies of the original input?
4. Can a comparison take place without a swap or shift? Give an example.
5. Why might two algorithms with equal comparison counts take different times?
6. What additional information is needed before choosing the implementation with the lowest measured time?

??? success "Check your answer — understanding questions" 1. Input storage holds the data being processed. Auxiliary storage is the additional working memory, such as indices, temporary lists or a recursion stack. 2. The unit gives the scale of the result, and the task description identifies which work the measurement includes. Without these, the result cannot be interpreted reliably. 3. A sort changes the input's order. Reusing that changed list can give another algorithm a different starting condition. 4. Yes. Bubble sort compares adjacent values `1` and `2` in ascending order and leaves them in place. 5. Comparisons account for only part of their work. Movement, copying, control operations and implementation details can differ. 6. Check memory requirements, correctness, application constraints and the relevance and reliability of the tested conditions. State whether required preparation is included.

## Revision checklist

- I can explain memory space, execution time and number of comparisons.
- I can distinguish input storage from auxiliary memory.
- I can apply a stated comparison-count convention consistently.
- I can count comparisons separately from swaps, shifts and copying.
- I can explain why comparison counts do not determine exact execution times.
- I can identify unfair input conditions in a sorting experiment.
- I can explain the value of repeated timings and stated measurement boundaries.
- I can justify a decision using both time and memory constraints.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-4-metrics-compare-algorithms.md)

[Revisit Benefits and drawbacks](2-11-3-benefits-drawbacks-learn.md) · [Revision reference: best, worst and average cases](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-5-choosing-algorithms.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.4, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF pp. 21–22.

Developed from the shared Topic 2.11 resource. Scenarios, illustrative measurements, worked examples and questions are original teaching material. Timings and memory figures on this page are supplied teaching examples, not measured benchmark results.
