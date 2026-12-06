---
title: 2.11.5 Best, worst and average cases
description: Reason about the best, worst and average cases of linear search, binary search, bubble sort, insertion sort and merge sort without Big O notation.
---

# 2.11.5 Best, worst and average cases

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-5-choosing-algorithms.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Searching](2-11-1-searching-learn.md), [Sorting](2-11-2-sorting-learn.md) and [Comparison metrics](2-11-4-metrics-compare-algorithms-learn.md) if you need to check the processes or counting rules.

## What you will learn

You will use logical reasoning to explain the **best case**, **worst case** and **average case** for common algorithms. You will consider both searches and all three sorts from Topic 2.11, identifying the input conditions and implementation choices that affect their work.

This page addresses **2.11.5**. Big O notation is not required. Focus on explaining what an algorithm does and why different inputs change the work required.

## Start with a problem

Two lists contain the same four numbers:

```text
List A: [1, 2, 3, 4]
List B: [4, 3, 2, 1]
```

Both contain four items, but insertion sort does much more movement on List B. Similarly, linear search may find a target immediately or inspect every item before finishing.

An input's **size** matters, but size alone does not describe all the work. Arrangement, target position and implementation also matter.

## Three ways to describe the work

### Explanation

For a stated input size and implementation:

| Case         | Meaning                                                                | Question to ask                                                 |
| ------------ | ---------------------------------------------------------------------- | --------------------------------------------------------------- |
| Best case    | The permitted input conditions that require the least work             | What lets this implementation finish with the least processing? |
| Worst case   | The permitted input conditions that require the most work              | What forces this implementation to do the most processing?      |
| Average case | The expected work across inputs, taking account of their probabilities | Which inputs are included, and how likely is each one?          |

Choose a measure of work, such as inspections, value comparisons or shifts. An input that maximises one measure need not be the only input that does so, or maximise every other measure in exactly the same way.

!!! note "Counting rules used on this page" - For a search, count one comparison of the target with a selected item as one **inspection**. Do not count individual equality and ordering expressions separately. - For a sort, count **comparisons between data values**, excluding loop-bound and index checks. - Count **swaps** and **shifts** separately from comparisons. - Use ascending order and distinct values in the worked sorting examples. - Binary search uses inclusive bounds and the lower midpoint when an interval has an even number of items.

!!! warning "Common mistake — best case means a smaller list"
Compare cases at the **same stated input size**. Finding the first item and finding the last item in a list of eight values are different cases for that size. Comparing one item with eight items changes the size as well as the conditions.

## Linear search

### Explanation

Linear search starts at the beginning and inspects items in sequence until it finds the target or reaches the end.

| Case                                                              | Input condition                | Reasoning                                                        |
| ----------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------- |
| Best successful case                                              | Target is the first item       | The first inspection succeeds, so the search stops.              |
| Worst case                                                        | Target is last or absent       | Every item must be inspected.                                    |
| Average successful case, assuming each position is equally likely | Target may occupy any position | Average the inspection counts for all possible target positions. |

An unsuccessful ordinary linear search inspects the entire list. There is no successful match to trigger an earlier stop.

!!! example "Worked example — average successful linear search"
Consider four distinct values:

    ```text
    [12, 7, 19, 4]
    ```

    Assume the search is **always successful**, and each of the four values is **equally likely** to be the target.

    | Target | Inspections |
    |---|---|
    | `12` | 1 |
    | `7` | 2 |
    | `19` | 3 |
    | `4` | 4 |

    The expected number of inspections is:

    ```text
    (1 + 2 + 3 + 4) / 4 = 2.5
    ```

    A particular search takes a whole number of inspections. The average of **2.5** describes the expected work across the stated possibilities, rather than the result of one search.

    An absent target requires four inspections, but absence is excluded from this particular average.

### Changing the assumptions changes the average

Suppose half the searches are unsuccessful. For the successful half, each position remains equally likely. The expected successful count is still `2.5`, while every unsuccessful search needs `4` inspections.

```text
Expected inspections = (0.5 × 2.5) + (0.5 × 4) = 3.25
```

The list size has not changed. The expected work changes because the search outcomes have different probabilities.

!!! warning "Common mistake — average means halfway between the extremes"
In the equally likely successful example, `2.5` happens to be halfway between `1` and `4`. That does not establish a general rule. Including unsuccessful searches with the probabilities above gives `3.25`, even though the best and worst counts remain `1` and `4`.

## Binary search

### Explanation

Binary search requires ordered data. It inspects the middle of the remaining interval and, if the target does not match, discards the half that cannot contain it.

The best successful case is a match at the **first midpoint**, requiring one inspection. A longer search follows several smaller intervals. The worst case follows one of the longest possible paths for the stated list size; an unsuccessful search may also follow a longest path before the interval becomes empty.

!!! example "Worked example — different paths through the same list"
Use the following ordered list:

    ```text
    [4, 7, 11, 18, 23, 31, 42]
    ```

    | Target | Values inspected | Inspections | Outcome |
    |---|---|---|---|
    | `18` | `18` | 1 | Found at the first midpoint |
    | `7` | `18, 7` | 2 | Found at the second midpoint |
    | `23` | `18, 31, 23` | 3 | Found after three inspections |
    | `20` | `18, 31, 23` | 3 | Not found; the remaining interval becomes empty |

    For this list and implementation, the best successful count is **one**, and the maximum inspection count is **three**.

    If each of the seven present values is equally likely to be the target, one value is found in one inspection, two in two inspections, and four in three inspections:

    ```text
    Expected successful inspections
      = (1 + 2 + 2 + 3 + 3 + 3 + 3) / 7
      = 17 / 7
      ≈ 2.43
    ```

    This average assumes a successful search with equally likely targets. It does not include preparation or unsuccessful searches.

Each unsuccessful midpoint inspection removes about half the remaining candidates. A much larger list therefore needs only a few additional inspections along its longest path. This explains the behaviour logically without requiring Big O notation.

## Bubble sort

### Explanation

Bubble sort compares adjacent values and swaps them when they are in the wrong order. The version used here reduces the upper boundary after each pass and **stops when a pass makes no swaps**.

For already ordered input, the first pass confirms that every adjacent pair is in order. No swaps occur, so this optimised version stops. Reverse-ordered distinct values require many swaps and all the necessary passes.

!!! example "Worked example — ordered and reverse-ordered input"
Compare two lists of four values.

    | Input | Comparisons per pass | Total comparisons | Total swaps |
    |---|---|---|---|
    | `[1, 2, 3, 4]` | `3`, then stop | 3 | 0 |
    | `[4, 3, 2, 1]` | `3, 2, 1` | 6 | 6 |

    For the reversed list, the pass results are:

    ```text
    Start:   [4, 3, 2, 1]
    Pass 1:  [3, 2, 1, 4]
    Pass 2:  [2, 1, 3, 4]
    Pass 3:  [1, 2, 3, 4]
    ```

    The ordered input is a best case for this implementation. The reversed input is a worst case, requiring the maximum number of swaps for these distinct values.

!!! warning "Common mistake — every bubble sort stops early"
The no-swap stopping rule is an implementation choice. A version that always completes all its scheduled passes still makes six comparisons on an ordered list of four items when using the same shrinking boundary. State the version before claiming its best-case comparison count.

## Insertion sort

### Explanation

Insertion sort takes the next key and places it into the correct position in the sorted prefix. Values larger than the key shift right to make room.

On ordered input, each key is already in the correct position. A comparison with the preceding value confirms this, with no shifts needed. On reverse-ordered distinct input, each new key must move to the beginning of the prefix, shifting every value already there.

!!! example "Worked example — counting comparisons and shifts"
Use the conventional insertion sort that scans the sorted prefix backwards and shifts while the preceding value is larger than the key.

    | Input | Key | Value comparisons for this key | Shifts for this key |
    |---|---|---|---|
    | `[1, 2, 3, 4]` | `2` | 1 | 0 |
    | | `3` | 1 | 0 |
    | | `4` | 1 | 0 |
    | **Ordered total** | | **3** | **0** |
    | `[4, 3, 2, 1]` | `3` | 1 | 1 |
    | | `2` | 2 | 2 |
    | | `1` | 3 | 3 |
    | **Reversed total** | | **6** | **6** |

    The reversed list requires `1 + 2 + 3 = 6` shifts. These counts exclude index checks and the final placement of each saved key.

Nearly ordered input often needs relatively few shifts, making insertion sort useful in that situation. Average-case work still depends on the assumed arrangements and their probabilities. It is not obtained simply by halving the reversed-input total.

## Merge sort

### Explanation

Conventional merge sort divides the collection into smaller parts, sorts those parts and merges the results. It still divides and merges when the original input is already ordered. It has no automatic equivalent of bubble sort's no-swap stop unless the implementation explicitly adds an optimisation.

The division pattern is determined by the size. During a merge, the number of value comparisons depends on how values from the two sorted halves interleave. Once one half is exhausted, the remaining values from the other half can be copied without further value comparisons.

!!! example "Worked example — different merge comparison counts"
Consider conventional top-down merge sort on four values, split into two equal halves. Sorting each pair requires one comparison, so those two pair merges require **two comparisons in total**.

    | Original input | Sorted halves before the final merge | Final-merge comparisons | Total value comparisons |
    |---|---|---|---|
    | `[1, 2, 3, 4]` | `[1, 2]` and `[3, 4]` | 2 | 4 |
    | `[1, 3, 2, 4]` | `[1, 3]` and `[2, 4]` | 3 | 5 |

    In the first final merge, compare `1` with `3`, then `2` with `3`. The left half is exhausted; copy `3` and `4`.

    In the second final merge, compare `1` with `2`, then `3` with `2`, then `3` with `4`. Copy the remaining `4`.

    For this four-item implementation, these illustrate the minimum and maximum value-comparison totals. Even the lower-count case still requires division, merging and copying.

Do not assume reverse order always maximises merge-sort comparisons. For four values, `[4, 3, 2, 1]` also needs four value comparisons with this implementation. The distribution of values between halves determines when one half becomes exhausted.

## Bring the reasoning together

| Algorithm               | Best-case reasoning                                  | Worst-case reasoning                                                         | What an average-case explanation must establish                    |
| ----------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Linear search           | First item matches                                   | Last item matches or target is absent                                        | Likelihood of each target position and of an unsuccessful search   |
| Binary search           | First midpoint matches                               | A longest search path is followed                                            | Probabilities of targets and absence, under stated midpoint rules  |
| Optimised bubble sort   | Ordered input gives a no-swap first pass             | Reverse-ordered distinct input needs many swaps and full passes              | Distribution of input arrangements and the stopping rule           |
| Insertion sort          | Ordered input needs no shifts                        | Reverse-ordered distinct input shifts every sorted-prefix value for each key | Distribution of arrangements and resulting insertion distances     |
| Conventional merge sort | Merges exhaust one half sooner, reducing comparisons | Interleaving keeps both halves active for more comparisons                   | Distribution of values between halves and the merge implementation |

These descriptions concern processing work. They do not imply exact elapsed times. Use [comparison metrics](2-11-4-metrics-compare-algorithms-learn.md) to distinguish counts from timings and memory use.

## Your turn

!!! question "Your turn — explain the cases"
**A. Linear search**

    A list contains six distinct values. Searches are always successful, and each position is equally likely to contain the target.

    1. State the best and worst inspection counts.
    2. Calculate the expected number of inspections.
    3. Explain what changes if the target is absent.

    **B. Sorting**

    Compare `[1, 2, 3, 4, 5]` with `[5, 4, 3, 2, 1]`.

    1. For optimised shrinking-boundary bubble sort, count value comparisons and swaps on each input.
    2. For the conventional insertion sort used above, count value comparisons and shifts on each input.
    3. Explain why the ordered bubble-sort count depends on its stopping rule.

    **C. Evaluate the claims**

    Correct each statement, giving a reason.

    - “Average case always means halfway between the best and worst counts.”
    - “Binary search always takes one inspection because it starts in the middle.”
    - “An ordered list means conventional merge sort has no work to do.”
    - “Reverse order must maximise comparisons for every sorting algorithm.”

??? success "Check your answer — explain the cases"
**A. Linear search**

    1. Best: **one inspection**, when the target is first. Worst: **six inspections**, when it is last.
    2. `(1 + 2 + 3 + 4 + 5 + 6) / 6 = 3.5` inspections on average under the stated successful-search assumptions.
    3. An absent target requires all six inspections. If unsuccessful searches are included in an average, their probability must be specified.

    **B. Sorting**

    | Algorithm and input | Value comparisons | Swaps or shifts |
    |---|---|---|
    | Optimised bubble sort, ordered | 4 | 0 swaps |
    | Optimised bubble sort, reversed | `4 + 3 + 2 + 1 = 10` | 10 swaps |
    | Insertion sort, ordered | 4 | 0 shifts |
    | Insertion sort, reversed | `1 + 2 + 3 + 4 = 10` | 10 shifts |

    Bubble sort stops after the first pass only because the implementation checks for a no-swap pass. Without that optimisation, a version completing every shrinking-boundary pass makes ten comparisons on the ordered input as well.

    **C. Evaluate the claims**

    - Average case is expected work under stated probabilities. It need not be the midpoint of the extremes.
    - Binary search takes one inspection only when the first midpoint matches. Otherwise it continues through smaller intervals.
    - Conventional merge sort still divides and merges ordered input. Ordered input does not remove its normal processing.
    - Different sorts respond to different arrangements. The four-value merge-sort example needs more comparisons for `[1, 3, 2, 4]` than for `[4, 3, 2, 1]`.

## Check your understanding

1. Why should the input size and implementation be stated when describing a best or worst case?
2. Which conditions give ordinary linear search its maximum inspection count?
3. Why can an average inspection count be a fraction when individual searches use whole numbers?
4. What allows the optimised bubble sort to finish after one pass on ordered input?
5. Why does reversed input require many insertion-sort shifts?
6. Why can merge-sort comparison counts differ even when the input size is unchanged?

??? success "Check your answer — understanding questions" 1. Changing size or implementation changes the work. The case description needs a fixed basis for comparison. 2. The target is last or absent, requiring inspection of every item. 3. An average combines the counts from several possible outcomes according to their probabilities; it need not equal any individual outcome. 4. It records whether a swap occurs and stops after a complete pass with none. 5. Each new key is smaller than all values in the sorted prefix, so those values must shift to make room. 6. Values can interleave differently between the sorted halves. This changes how many comparisons occur before one half is exhausted.

## Revision checklist

- I can define best, worst and average cases for a stated size and implementation.
- I can identify the best and worst ordinary linear-search cases.
- I can calculate a small average under explicit probability assumptions.
- I can explain why absence may change a search average.
- I can explain short and long binary-search paths.
- I can connect bubble sort's best case to its no-swap stopping rule.
- I can explain insertion-sort shifts on ordered and reversed input.
- I can explain why conventional merge sort still processes ordered input.
- I can distinguish comparison counts from swaps, shifts and execution time.
- I can reason about these cases without using Big O notation.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-5-choosing-algorithms.md)

[Revisit Comparison metrics](2-11-4-metrics-compare-algorithms-learn.md) · [Revision reference: search suitability](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-6-suitability-search-algorithms.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.5, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF pp. 21–22.

Developed from the shared Topic 2.11 resource. Scenarios, worked examples and questions are original teaching material. Counts apply to the stated implementations and counting conventions.
