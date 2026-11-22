---
title: 2.11.1 Searching
description: Learn how linear and binary search work through worked traces and independent practice.
---

# 2.11.1 Searching

[![Open the sorting revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-1-searching.md)

!!! info "Learn and practise"
Follow the explanations and worked examples, then complete **Your turn** before opening **Check your answer**.

    [Open the revision reference](https://paulmckillop.com/btg/ca102-intro-to-programming/2-11-common-algorithms/2-11-1-searching/)

## What you will learn

You will learn how **linear search** and **binary search** locate a target value, trace their steps and recognise situations in which each can be used.

The curriculum focus is **2.11.1**. Detailed comparison of benefits and drawbacks, performance metrics, cases and suitability is developed in aspects **2.11.3–2.11.6**.

## Start with a problem

A booking system holds these participant identifiers:

| Index      | 0   | 1   | 2   | 3   | 4   | 5   | 6   |
| ---------- | --- | --- | --- | --- | --- | --- | --- |
| Identifier | 4   | 7   | 11  | 18  | 23  | 31  | 42  |

You need to find identifier **23**. How could the system decide which values to examine?

A **search algorithm** is a defined sequence of steps for locating a target in a collection. Its result might be a position or a statement that the target was not found.

!!! note "Reading the traces" - **Target** means the value being sought. - **Index** means a position in the list. Indices start at **0**. - The lists on this page use ascending order when binary search is applied. - Each trace row records one inspected item and the decision made about it. - **Not found** is a result, not an unchecked index.

## Linear search

### Explanation

Linear search starts at the first item and examines values in sequence. At each position, it compares the current value with the target.

- If they match, the search succeeds.
- If they differ, it moves to the next position.
- If it reaches the end without a match, it reports **not found**.

Linear search can be applied to **unsorted data**. It does not use ordering to decide where to look next. It is useful for a small collection or a straightforward search through data in its existing order.

### Worked example

!!! example "Worked example — find 23 using linear search"
**Target:** 23  
 **Data:** `[4, 7, 11, 18, 23, 31, 42]`

    | Step | Index inspected | Value inspected | Decision |
    |---|---|---|---|
    | 1 | 0 | 4 | No match. Move to index 1. |
    | 2 | 1 | 7 | No match. Move to index 2. |
    | 3 | 2 | 11 | No match. Move to index 3. |
    | 4 | 3 | 18 | No match. Move to index 4. |
    | 5 | 4 | 23 | Match. Return index 4 and stop. |

    **Result:** identifier 23 is at index **4**. Five items were inspected.

    Values 31 and 42 are not inspected because the target has already been found.

### When the target is absent

If the target were **20**, linear search would examine all seven items. After index 6, there is no next item to inspect, so it would report **not found**.

!!! warning "Common mistake — stopping too soon"
Finding a value larger than the target does not justify stopping a general linear search of unsorted data. The target could appear later. The version taught here continues until a match or the end of the list.

## Binary search

### Explanation

Binary search uses **ordered data** to rule out part of the collection after each unsuccessful comparison.

It keeps track of the candidate interval using a **low index** and a **high index**. It inspects the middle item in that interval.

- If the middle value matches the target, return its index.
- If the target is smaller, continue in the left half.
- If the target is larger, continue in the right half.
- If the interval becomes empty, report **not found**.

The middle item has already been checked. Exclude it when moving a boundary, so the candidate interval gets smaller.

!!! note "Reading the binary-search traces"
**Low** and **high** are inclusive candidate indices. Choose the lower middle when an interval has an even number of items.

    ```text
    middle = (low + high) // 2
    ```

    Here `//` means whole-number division. For low 0 and high 5, the middle is 2.

    After ruling out the middle, set `high = middle - 1` or `low = middle + 1`. An empty interval has `low > high`.

Binary search is useful when a collection is already ordered and its middle positions can be accessed efficiently, such as an ordered array of identifiers used for repeated lookups. If the data is unsorted, preparing it for binary search introduces additional work.

### Worked example

!!! example "Worked example — find 23 using binary search"
**Target:** 23  
 **Data:** `[4, 7, 11, 18, 23, 31, 42]`

    | Step | Low | High | Middle | Value inspected | Decision |
    |---|---|---|---|---|---|
    | 1 | 0 | 6 | 3 | 18 | 23 is larger. Set low to 4. |
    | 2 | 4 | 6 | 5 | 31 | 23 is smaller. Set high to 4. |
    | 3 | 4 | 4 | 4 | 23 | Match. Return index 4 and stop. |

    **Result:** identifier 23 is at index **4**. Three items were inspected.

    After inspecting 18, the algorithm rules out indices 0–3 because their values cannot be 23 in this ascending list. After inspecting 31, only index 4 remains possible.

### Worked example with an absent target

!!! example "Worked example — search for 20"
**Target:** 20  
 **Data:** `[4, 7, 11, 18, 23, 31, 42]`

    | Step | Low | High | Middle | Value inspected | Decision |
    |---|---|---|---|---|---|
    | 1 | 0 | 6 | 3 | 18 | 20 is larger. Set low to 4. |
    | 2 | 4 | 6 | 5 | 31 | 20 is smaller. Set high to 4. |
    | 3 | 4 | 4 | 4 | 23 | 20 is smaller. Set high to 3. |

    Now **low is 4** and **high is 3**. The interval is empty, so report **not found**. Three items were inspected.

!!! warning "Common mistake — using binary search on unsorted data"
Binary search relies on ordering to justify discarding a half. For `[23, 7, 11, 18, 4, 31, 42]`, inspecting middle value 18 and discarding everything to its left would discard the target 23.

!!! warning "Common mistake — keeping a rejected middle"
Moving low to the middle itself can leave the same candidate interval unchanged. Move past the rejected middle using `middle + 1` or `middle - 1`.

## Compare the approaches

Both searches found the same identifier at the same index, but followed different routes.

| Feature                         | Linear search                      | Binary search                                 |
| ------------------------------- | ---------------------------------- | --------------------------------------------- |
| How it chooses an item          | Examine the next item in sequence. | Examine the middle of the candidate interval. |
| Ordering requirement            | Works without sorting.             | Requires ordered data.                        |
| What follows a mismatch         | Move to the next item.             | Rule out the middle and one half.             |
| How an absent result is reached | Reach the end without a match.     | Reduce the candidate interval to empty.       |

The inspection totals above describe these particular examples. A target at the first index would be found immediately by linear search. Further aspects examine comparisons and suitability in more depth.

## Your turn

!!! question "Your turn — trace both searches"
Use this ascending list and target **29**.

    | Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
    |---|---|---|---|---|---|---|---|---|
    | Value | 3 | 8 | 12 | 17 | 21 | 29 | 34 | 40 |

    1. Trace linear search. Record the index, value and decision for every step.
    2. Trace binary search. Record low, high, middle, value and decision. Use the lower-middle convention.
    3. State the returned index and number of items inspected for each search.
    4. Trace binary search for absent target **22** and explain its stopping condition.

    **Produce:** two successful-search trace tables, one absent-search trace table and a short explanation of the results. Use the worked examples above as your recording models.

??? success "Check your answer — completed traces"
**Linear search for 29**

    | Step | Index inspected | Value inspected | Decision |
    |---|---|---|---|
    | 1 | 0 | 3 | No match. Continue. |
    | 2 | 1 | 8 | No match. Continue. |
    | 3 | 2 | 12 | No match. Continue. |
    | 4 | 3 | 17 | No match. Continue. |
    | 5 | 4 | 21 | No match. Continue. |
    | 6 | 5 | 29 | Match. Return index 5. |

    **Binary search for 29**

    | Step | Low | High | Middle | Value inspected | Decision |
    |---|---|---|---|---|---|
    | 1 | 0 | 7 | 3 | 17 | Set low to 4. |
    | 2 | 4 | 7 | 5 | 29 | Match. Return index 5. |

    Both searches return index **5**. Linear search inspects six items; binary search inspects two.

    **Binary search for 22**

    | Step | Low | High | Middle | Value inspected | Decision |
    |---|---|---|---|---|---|
    | 1 | 0 | 7 | 3 | 17 | Set low to 4. |
    | 2 | 4 | 7 | 5 | 29 | Set high to 4. |
    | 3 | 4 | 4 | 4 | 21 | Set low to 5. |

    Low is now **5** and high is **4**. The empty interval proves that no unchecked candidate remains. Report **not found** after three inspections.

## Check your understanding

1. Why can linear search work on an unsorted list?
2. Why does binary search require ordered data?
3. Why is index 0 different from a “not found” result?
4. Why must binary search move its boundary past a rejected middle item?
5. A system holds twelve unsorted names in arrival order. Explain why linear search is a reasonable way to find one name.

??? success "Check your answer — suggested explanations" 1. It examines items sequentially and does not discard unchecked items on the assumption that they are ordered. 2. Ordering establishes which half can contain the target after comparing it with the middle value. 3. Index 0 is the valid position of the first item. A separate result must indicate that there is no match. Some implementations use -1 or a Boolean result, according to their defined contract. 4. The middle has already been ruled out. Excluding it ensures that the interval shrinks and prevents repeated checks of an unchanged interval. 5. Linear search can inspect the names directly without sorting or changing their arrival order. For a small one-off lookup, this is a reasonable approach.

## Revision checklist

- I can explain how linear search examines a collection.
- I can explain the ordering requirement for binary search.
- I can trace both searches using indices and explicit decisions.
- I can recognise successful and unsuccessful stopping conditions.
- I can identify a suitable use for each algorithm.

[Return to the revision reference for 2.11.1 Searching](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-1-searching.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.1, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF p. 21.

Adapted from the shared Topic 2.11 teaching resource. The additional traces, practice data and explanations are original teaching material. They are not official Pearson assessment questions.
