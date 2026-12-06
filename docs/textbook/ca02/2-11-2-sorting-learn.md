---
title: 2.11.2 Sorting
description: Learn bubble, insertion and merge sort through worked traces and independent practice.
---

# 2.11.2 Sorting

[![Open the sorting revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-2-sorting.md)

!!! info "Learn and practise"
Read each explanation, follow its **Worked example**, then complete **Your turn** before opening **Check your answer**.

    [Revisit the searching learning page](2-11-1-searching-learn.md)

## What you will learn

You will learn how **bubble sort**, **insertion sort** and **merge sort** arrange data, trace their steps and recognise situations where they are used.

This page addresses **2.11.2**. The [benefits and drawbacks revision page](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-3-analysis-search-sort.md) and [sorting suitability revision page](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-7-suitability-sort-algorithms.md) develop comparisons and judgements further.

## Start with a problem

A booking system receives four participant identifiers in arrival order:

| Index      | 0   | 1   | 2   | 3   |
| ---------- | --- | --- | --- | --- |
| Identifier | 5   | 2   | 4   | 1   |

The system needs the identifiers in ascending order: `[1, 2, 4, 5]`. Several algorithms can produce this result, but the steps they take differ.

!!! note "Reading the traces" - **Ascending order** runs from the smallest value to the largest. - A **comparison** checks the relationship between values. - A **swap** exchanges two values. A **shift** moves a value to another position. - An **index** identifies a position, starting at 0. - A **pass** is a traversal of the relevant part of a collection. Its meaning depends on the algorithm. - Traces show the state after the action named in the first column. Keep all original values, including duplicates.

## Bubble sort

### Explanation

Bubble sort compares neighbouring values. For ascending order, swap them when the left value is larger than the right value.

Work from left to right through the unsorted part. After a complete pass, its largest value is at the right-hand end. That value is in its final position, so the next pass can stop one position earlier.

Repeat until the list is ordered. An optimised version records whether any swaps occurred and stops after a pass with no swaps.

### Worked example

!!! example "Worked example — the first bubble-sort pass"
**Input:** `[5, 2, 4, 1]`  
 **Required order:** ascending

    | Action | Values compared | Decision | Whole list afterwards |
    |---|---|---|---|
    | Compare indices 0 and 1 | 5 and 2 | Swap because 5 > 2. | [2, 5, 4, 1] |
    | Compare indices 1 and 2 | 5 and 4 | Swap because 5 > 4. | [2, 4, 5, 1] |
    | Compare indices 2 and 3 | 5 and 1 | Swap because 5 > 1. | [2, 4, 1, 5] |

    **After pass 1:** `[2, 4, 1, 5]`. The largest value, 5, is in its final position. The other values still need sorting.

!!! example "Worked example — finish the bubble sort"

| Pass | Starting list | Comparisons and actions                                | List after the pass |
| ---- | ------------- | ------------------------------------------------------ | ------------------- |
| 2    | [2, 4, 1, 5]  | Keep 2 and 4; swap 4 and 1. Leave final value 5 alone. | [2, 1, 4, 5]        |
| 3    | [2, 1, 4, 5]  | Swap 2 and 1. Leave final values 4 and 5 alone.        | [1, 2, 4, 5]        |

    **Result:** `[1, 2, 4, 5]`. The shrinking-boundary version has completed the required passes. If an implementation instead relies on a no-swap stopping check, state that rule when tracing it.

### When it is used

Bubble sort is straightforward to demonstrate and can handle a very small collection. Repeated comparisons and swaps make it an unattractive choice for large disordered collections. An early-stop version recognises an already ordered list after one no-swap pass.

!!! warning "Common mistake — assuming one pass sorts everything"
After the first pass, the largest value is correctly placed. Smaller values can still be out of order. In the example, 1 remains behind 2 and 4.

## Insertion sort

### Explanation

Insertion sort builds an ordered section at the left of the list. Initially, the first value forms a one-item sorted section.

Take the next value and retain it as the **key**. Compare it with values in the sorted section, moving from right to left. Shift values larger than the key one position right. Insert the key into the gap left behind.

The sorted section grows by one value after each insertion. Stop when every value belongs to it.

!!! note "Reading the insertion-sort traces"
A **sorted prefix** is the ordered section at the start of the list. The key is retained separately while values shift. During shifting, a whole-list display can temporarily show a repeated value because the key has not yet been inserted. The completed insertion must preserve the original collection.

### Worked example

!!! example "Worked example — grow the sorted section"
**Input:** `[5, 2, 4, 1]`  
 **Required order:** ascending

    | Insertion | Key | What happens | Whole list after insertion | Sorted prefix |
    |---|---|---|---|---|
    | 1 | 2 | Shift 5 right; insert 2 at index 0. | [2, 5, 4, 1] | [2, 5] |
    | 2 | 4 | Shift 5 right; stop at 2; insert 4 after 2. | [2, 4, 5, 1] | [2, 4, 5] |
    | 3 | 1 | Shift 5, then 4, then 2 right; insert 1 at index 0. | [1, 2, 4, 5] | [1, 2, 4, 5] |

    **Result:** `[1, 2, 4, 5]`.

!!! example "Worked example — examine the insertion of key 4"
Start from `[2, 5, 4, 1]` and retain key **4** separately.

    | Action | List during the operation | Reason |
    |---|---|---|
    | Retain key 4 | [2, 5, 4, 1] | Keep the key safe before moving values. |
    | Shift 5 from index 1 to index 2 | [2, 5, 5, 1] | 5 is larger than the key. |
    | Compare key 4 with 2 | [2, 5, 5, 1] | 2 is smaller, so stop shifting. |
    | Insert key at index 1 | [2, 4, 5, 1] | Place 4 in the gap between 2 and 5. |

    The temporary duplicate 5 is expected during shifting. The separately retained key restores the correct collection when inserted.

### When it is used

Insertion sort is useful for small or nearly ordered collections. A newly added value can be inserted into an existing ordered section. A value far from its correct position may require many shifts.

!!! warning "Common mistake — losing the key"
Store the key before shifting. Otherwise, overwriting its original position can lose the value you intend to insert.

## Merge sort

### Explanation

Merge sort divides a collection into smaller parts, sorts those parts and merges them into an ordered result.

1. Split the list into two smaller parts.
2. Continue splitting until each part has at most one value. Such a part is already ordered.
3. Merge ordered parts by repeatedly comparing their first remaining values and taking the smaller.
4. When one part is exhausted, append the remaining values from the other part.
5. Continue merging until one ordered collection remains.

### Worked example

!!! example "Worked example — split and merge"
**Input:** `[5, 2, 4, 1]`  
 **Required order:** ascending

    | Stage | Parts | What this means |
    |---|---|---|
    | Original list | [5, 2, 4, 1] | The complete unsorted input. |
    | First split | [5, 2] and [4, 1] | Two smaller parts, still unsorted. |
    | Split again | [5], [2], [4], [1] | Each singleton part is ordered. |
    | Merge singletons | [2, 5] and [1, 4] | Compare 5 with 2, and 4 with 1. |
    | Final merge | [1, 2, 4, 5] | Merge the two ordered pairs. |

    Splitting preserves the values; merging places them in order.

!!! example "Worked example — examine the final merge"
**Left part:** `[2, 5]`  
 **Right part:** `[1, 4]`

    | Step | First remaining left value | First remaining right value | Action | Output so far |
    |---|---|---|---|---|
    | 1 | 2 | 1 | Take 1 from the right. | [1] |
    | 2 | 2 | 4 | Take 2 from the left. | [1, 2] |
    | 3 | 5 | 4 | Take 4 from the right. | [1, 2, 4] |
    | 4 | 5 | Right part exhausted | Append remaining left value 5. | [1, 2, 4, 5] |

    There are three value comparisons in this final merge. Appending the remaining 5 needs no comparison with a right-hand value.

### When it is used

Conventional merge sort is useful for larger disordered collections when temporary storage is available. It combines ordered parts systematically. Its conventional array/list implementation needs additional storage for merging.

!!! warning "Common mistake — merging unsorted parts"
The merge step assumes both inputs are ordered. Simply splitting `[5, 2, 4, 1]` into `[5, 2]` and `[4, 1]` does not establish that condition. Sort the smaller parts before merging them.

!!! note "Odd-sized parts and equal values"
An odd-sized list can split into parts of different sizes, such as three values and two values. Continue until each part has at most one value.

    Keep every occurrence of a duplicate. When merging equal values, taking the left value first preserves their relative order between the two parts.

## Compare the processes

| Feature               | Bubble sort                                            | Insertion sort                                         | Merge sort                                                      |
| --------------------- | ------------------------------------------------------ | ------------------------------------------------------ | --------------------------------------------------------------- |
| Central action        | Compare and possibly swap neighbours.                  | Shift larger values and insert a retained key.         | Split into parts and merge ordered parts.                       |
| Progress to recognise | A final ordered section grows at the right.            | A sorted prefix grows at the left.                     | Small ordered parts combine into larger ones.                   |
| Example use           | A very small collection or demonstration.              | A small or nearly ordered collection.                  | A larger disordered collection with suitable temporary storage. |
| Complete result       | One ordered collection containing all original values. | One ordered collection containing all original values. | One ordered collection containing all original values.          |

## Your turn

!!! question "Your turn — sort the same input three ways"
**Input:** `[6, 3, 5, 2]`  
 **Required order:** ascending

    1. For bubble sort, record the list after each complete left-to-right pass, reducing the right boundary each time.
    2. For insertion sort, record each key, the values shifted and the list after insertion.
    3. For merge sort, show the splits, ordered pairs and final result. Trace each decision in the final merge.
    4. Explain what must remain true about the values in the collection after sorting.

    **Produce:** labelled traces for all three algorithms and one sentence checking the completed result. Use the worked-example tables as recording models.

??? success "Check your answer — completed traces"
**Bubble sort**

    | Pass | Comparisons and actions | List after the pass |
    |---|---|---|
    | 1 | Swap 6 with 3; swap 6 with 5; swap 6 with 2. | [3, 5, 2, 6] |
    | 2 | Keep 3 and 5; swap 5 with 2. | [3, 2, 5, 6] |
    | 3 | Swap 3 with 2. | [2, 3, 5, 6] |

    **Insertion sort**

    | Key | Values shifted right | List after insertion |
    |---|---|---|
    | 3 | 6 | [3, 6, 5, 2] |
    | 5 | 6 | [3, 5, 6, 2] |
    | 2 | 6, 5, 3 | [2, 3, 5, 6] |

    **Merge sort**

    Split into `[6, 3]` and `[5, 2]`, then `[6]`, `[3]`, `[5]`, `[2]`. Merge the singletons to produce `[3, 6]` and `[2, 5]`.

    | Step | Compared values | Action | Output so far |
    |---|---|---|---|
    | 1 | 3 and 2 | Take 2. | [2] |
    | 2 | 3 and 5 | Take 3. | [2, 3] |
    | 3 | 6 and 5 | Take 5. | [2, 3, 5] |
    | 4 | Right part exhausted | Append 6. | [2, 3, 5, 6] |

    **Check:** the result is ascending and contains exactly the original values, with the same number of occurrences of each.

## Check your understanding

1. After one complete ascending bubble-sort pass, which value is guaranteed to be in its final position?
2. What is a sorted prefix in insertion sort?
3. Why is an insertion key retained separately?
4. What condition must hold for both inputs to a merge step?
5. What should a merge do when one input part is exhausted?
6. If the input contains two occurrences of 4, how many must the sorted output contain?

??? success "Check your answer — suggested explanations" 1. The largest value in the part traversed is placed at its right-hand end. On the first pass, this is the largest value in the entire list. 2. It is the ordered section at the left of the list. Each completed insertion extends it by one value. 3. Shifts can overwrite its original position. Retaining the key keeps it available for insertion into the correct gap. 4. Both parts must already be ordered using the same ordering rule. 5. Append the remaining values from the other part in their existing order. 6. Two. Sorting changes order while preserving all occurrences.

## Revision checklist

- I can explain and trace adjacent comparisons and swaps in bubble sort.
- I can explain how a shrinking boundary or a no-swap pass affects stopping.
- I can identify the key, shifts and growing sorted prefix in insertion sort.
- I can show splitting and merging in merge sort.
- I can trace a merge using the first remaining value in each ordered part.
- I can give a suitable use for each algorithm.
- I can check that a sorted result preserves all original values.

[![Open the sorting revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-2-sorting.md)

[Return to the searching learning page](2-11-1-searching-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.2, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF p. 21.

Developed from the shared Topic 2.11 teaching resource. The detailed traces, practice data and explanations are original teaching material.
