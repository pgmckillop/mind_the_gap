---
title: 2.11.6 Suitability of searching algorithms
description: Make justified choices between linear and binary search by considering data order, size, preparation, updates and the required result.
---

# 2.11.6 Suitability of searching algorithms

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-6-suitability-search-algorithms.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Searching](2-11-1-searching-learn.md), [Comparison metrics](2-11-4-metrics-compare-algorithms-learn.md) and [Best, worst and average cases](2-11-5-best-worst-average-cases-learn.md) if you need to check the processes or evidence used in a decision.

## What you will learn

You will make justified judgements about the suitability of **linear search** and **binary search** for a particular task. You will connect the choice to the data, the number of searches, preparation and update costs, and the result the application needs.

This page addresses **2.11.6**. A strong answer explains why an algorithm fits the stated circumstances, considers a plausible alternative and identifies a limitation. Big O notation is not required.

## Start with a problem

An activity centre has two searching tasks:

- A receptionist checks one name in a short, unsorted list of today's arrivals.
- A booking system repeatedly looks up identifiers in a large array already maintained in identifier order.

Both tasks involve finding a value, but they need not use the same algorithm. The existing organisation of the data and the frequency of searching change the decision.

## Begin with the requirement

### Explanation

Before choosing an algorithm, establish what the search must achieve and what conditions apply.

| Question                                 | Why the answer matters                                                                                         |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| What result is required?                 | Finding any match, the first match or every match can require different stopping rules.                        |
| Is the data ordered by the search key?   | Binary search requires suitable ordering by the value being compared. Linear search can process unsorted data. |
| How large is the collection?             | Avoiding many inspections matters more on a large collection, although other costs still count.                |
| How many searches will be performed?     | Preparing an ordered collection may be worthwhile for repeated searches but excessive for one small search.    |
| How often does the data change?          | Insertions and changes to keys can create work to maintain order.                                              |
| Must the original order be preserved?    | Sorting in place can destroy a meaningful order, such as arrival order.                                        |
| Can midpoint items be accessed directly? | An array supports direct index access; locating a midpoint in other structures may itself require traversal.   |
| What time and memory constraints apply?  | The complete solution must fit the application's limits, including any preparation or additional collection.   |

The **search key** is the value used to find a record, such as a booking identifier. Being sorted by surname does not make a collection suitable for binary search by booking identifier.

!!! warning "Common mistake — the list is sorted, so binary search will work"
Check **which field establishes the order**. Binary search by identifier needs ordering by identifier, using a comparison rule consistent with that order. Ordering by an unrelated field does not meet the requirement.

## When linear search is suitable

### Explanation

Linear search examines items in sequence. It is often a suitable choice when:

- The collection is short and a simple scan meets the response requirement.
- The data is unsorted and only one or a few searches are needed.
- The current order must be retained.
- Finding the first matching item in the existing sequence is required.
- Updates are frequent and maintaining an ordered array would add unnecessary work.

A linear search can stop at the first match. If all matches are required, it must continue and record each one. If no match exists, an ordinary linear search examines every item.

!!! example "Worked example — one check in an arrival list"
A receptionist needs to check whether a visitor is in an **unsorted list of 12 arrivals**. The list must retain arrival order, and only one check is needed.

    **Recommendation:** use linear search.

    **Reasoning:** it can search the data as supplied, inspect at most 12 names and preserve arrival order. That is a small amount of work for this task.

    **Alternative:** binary search would require an appropriately ordered collection. Sorting the arrival list in place would lose its meaningful order. Sorting a copy would preserve the original, but add preparation and storage for a single small search.

    **Limitation:** linear search may examine all 12 names if the visitor is last or absent. If the workload becomes much larger and involves repeated lookups, reconsider the choice.

!!! note "Preserving order"
Searching does not itself require rearranging the collection. The order issue arises when data must be sorted to prepare for binary search. A sorted copy can preserve the original, but its creation, memory use and maintenance belong in the decision.

## When binary search is suitable

### Explanation

Binary search repeatedly compares the target with a midpoint and discards the half that cannot contain a match. It is often suitable when:

- Data is already ordered by the search key, or ordering can be maintained at an acceptable cost.
- The collection is large.
- Many searches are expected.
- Items can be accessed directly by index.
- The implementation's treatment of matches and missing values meets the application's requirements.

The ordered data is a precondition. Without it, discarding a half can remove the part that actually contains the target.

!!! example "Worked example — repeated directory lookups"
A directory contains **1,023 unique identifiers** in an ascending array. It receives thousands of lookups, and changes are infrequent.

    **Recommendation:** use binary search.

    **Reasoning:** the array already meets the ordering requirement and supports direct midpoint access. Each unsuccessful midpoint inspection removes about half the candidates. A search needs at most **ten item inspections** for this array using conventional binary search.

    A longest path reduces the candidate counts as follows:

    ```text
    Before inspection: 1,023 candidates
    After inspection 1: at most 511 remain
    After inspection 2: at most 255 remain
    After inspection 3: at most 127 remain
    After inspection 4: at most 63 remain
    After inspection 5: at most 31 remain
    After inspection 6: at most 15 remain
    After inspection 7: at most 7 remain
    After inspection 8: at most 3 remain
    After inspection 9: at most 1 remains
    Inspection 10: find that item or eliminate it
    ```

    **Alternative:** linear search would work correctly but could inspect all 1,023 items on a late or unsuccessful lookup. Repeating that work thousands of times makes avoiding inspections useful.

    **Limitation:** future insertions must preserve identifier order. If updates become frequent, include the cost of maintaining the ordered array when reviewing the design.

The inspection counts explain the processing advantage under these conditions. They do not establish an exact execution-time ratio between implementations.

## Include preparation and maintenance

### Explanation

Compare the whole task the application actually performs. An initially unsorted collection must be prepared before binary search can be used correctly. If only one lookup is needed, sorting may cost more than scanning the collection once.

For many lookups, a single preparation cost can be shared across the searches. This advantage depends on how much work is required to keep the data ordered as it changes.

| Situation                                      | Effect on the decision                                                   |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| Data already ordered by the search key         | Binary search can use the existing order.                                |
| One lookup in a small unsorted collection      | Linear search avoids preparation that may not be recovered.              |
| Many lookups in a largely unchanged collection | Preparing order once may be worthwhile.                                  |
| Frequent insertions into an ordered array      | Values may need to move to make room in the correct position.            |
| Search-key values change                       | Records may need repositioning to retain the required order.             |
| Original order must remain available           | An additional ordered copy may require extra memory and synchronisation. |

!!! example "Worked example — preparation changes the comparison"
These are **illustrative supplied timings**, not measured benchmark results. Assume the collection does not change during the searches and the figures represent the relevant workload.

    - Linear search takes `2 ms` per lookup.
    - Preparing an ordered collection takes `30 ms` once.
    - Binary search then takes `0.2 ms` per lookup.

    | Number of lookups | Linear-search total | Preparation plus binary-search total |
    |---|---|---|
    | 1 | `2 ms` | `30 + 0.2 = 30.2 ms` |
    | 10 | `20 ms` | `30 + 2 = 32 ms` |
    | 100 | `200 ms` | `30 + 20 = 50 ms` |

    Under these assumptions, linear search takes less total time for one or ten lookups. Preparation followed by binary search takes less total time for 100 lookups.

    If the collection changes and needs further maintenance, that extra work must be added. These figures support a decision for the supplied conditions; they are not general timing rules for all searches.

!!! warning "Common mistake — updates automatically rule out binary search"
Frequent updates create a cost to investigate. They do not prove that binary search is unsuitable. A system with many more lookups than updates may still benefit from maintained ordering. Base the judgement on the expected workload and relevant constraints.

## Make sure the result is correct

### Explanation

A fast search is useful only if it returns the required result.

| Required result                      | Linear search                                  | Binary search                                                                                          |
| ------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Any matching record                  | Can stop at the first match encountered        | Ordinary binary search can stop at a matching midpoint                                                 |
| First match in the existing sequence | Scanning from the beginning naturally finds it | Ordinary binary search does not guarantee it; ordering or position requirements need careful treatment |
| First occurrence in a sorted array   | Can scan from the beginning                    | Needs an adapted search that continues towards earlier matching positions                              |
| All matches                          | Continue scanning and collect matches          | Needs additional work to locate the matching range or collect neighbouring matches                     |
| No matching record                   | Report absence after the scan finishes         | Report absence when the candidate interval becomes empty                                               |

There is no need to implement the adapted variants here. Recognise when the ordinary version's stopping rule is insufficient.

!!! example "Worked example — duplicate values"
Search for `8` in the sorted array below. Indices begin at zero, and binary search selects the lower midpoint when necessary.

    ```text
    Values:  [3, 8, 8, 8, 12]
    Indices:  0  1  2  3   4
    ```

    Ordinary binary search inspects index `2`, finds `8` and can return immediately. This is correct when **any occurrence** is acceptable.

    If the application requires the **first occurrence**, index `1` is required. Returning index `2` does not meet that requirement. Use an adapted binary search or another suitable method.

    Linear search from index `0`, stopping at its first match, returns index `1`. This shows why the required result belongs in the decision, alongside processing costs.

## Build a justified recommendation

Use this structure to develop an answer:

1. **Choose** an algorithm for the stated task.
2. **Connect** its behaviour to specific facts about the input and workload.
3. **Compare** it with a plausible alternative, including preparation where relevant.
4. **Qualify** the judgement with a limitation or a condition that could change it.

!!! example "Worked example — a developed recommendation"
“Binary search is suitable because the large array is already ordered by booking identifier and the system performs many identifier lookups. Direct midpoint access allows each inspection to eliminate about half the remaining candidates. Linear search offers no saving in preparation here because the required ordering already exists, and it could inspect every record on an unsuccessful lookup. Maintaining order during updates remains an additional cost, so the choice should be reviewed if updates become frequent.”

    The explanation uses the scenario's facts, explains the mechanism, considers an alternative and identifies a limitation.

## Your turn

!!! question "Your turn — choose and justify a search"
For each situation, recommend a searching approach. Give a reason linked to the scenario, consider the alternative and identify one limitation or condition to check.

    **A. A single equipment check**

    A technician checks one serial number against an unsorted list of 18 items. The list must remain in collection order.

    **B. An established catalogue**

    A catalogue holds 50,000 unique product identifiers in an ascending array. Staff perform several thousand identifier lookups each day. A scheduled overnight process applies updates and restores identifier order.

    **C. The wrong ordering**

    A customer array is sorted by surname. The program needs to search by a unique customer number. Only one lookup is currently required, and there is no customer-number index or ordered copy.

    **D. A changed result requirement**

    An ordered array contains duplicate booking dates. An existing binary search returns any matching date, but the new requirement is to return the first occurrence in the sorted array.

    **E. Evaluate a claim**

    A developer says: “Binary search is always the best choice because it makes fewer comparisons.” Identify at least three missing considerations.

??? success "Check your answer — choose and justify a search"
**A. A single equipment check**

    Linear search is suitable. It can inspect the supplied sequence directly, preserve collection order and examine at most 18 items. Binary search needs ordering by serial number; preparing a copy adds work and storage for one small lookup. Linear search's limitation is that a missing or late target requires examining the whole list.

    **B. An established catalogue**

    Binary search is suitable during the period when the array is correctly ordered. Its repeated halving avoids long scans across 50,000 identifiers, and many daily lookups can benefit. Linear search remains correct but may inspect every item on an unsuccessful lookup. The overnight maintenance cost and the availability of correctly ordered data during updates must be considered.

    **C. The wrong ordering**

    Linear search is suitable for this single lookup because surname order does not permit binary search by customer number. Creating customer-number order would add preparation for one lookup. If identifier lookups become frequent, an appropriately ordered structure could be considered. A late or absent number still requires a complete linear scan.

    **D. A changed result requirement**

    Adapt the binary search to locate the first occurrence; do not retain a stopping rule that returns any match. Linear search from the beginning also finds the first occurrence, but could inspect many preceding records. The choice should consider collection size and lookup frequency, and the adapted implementation must be checked against duplicate cases.

    **E. Evaluate a claim**

    Missing considerations include ordering by the search key, preparation cost, collection size, number of searches, update frequency, midpoint access, memory constraints and the required treatment of duplicates. Fewer inspections do not establish the shortest total time for every workload.

## Check your understanding

1. Why is linear search often suitable for one lookup in a short unsorted list?
2. What conditions make binary search suitable for repeated lookups?
3. Why should sorting and update costs be included in a recommendation?
4. Can an array sorted by surname automatically support binary search by identifier? Explain.
5. Does ordinary binary search guarantee the first duplicate? Explain.
6. What makes a recommendation stronger than “binary search is faster”?

??? success "Check your answer — understanding questions" 1. It processes the input as supplied without requiring sorting, and a short scan may meet the response requirement. 2. The collection is ordered by the search key, midpoint access is efficient, and the saved inspections across repeated lookups justify any preparation and maintenance costs. 3. They are part of making and keeping the data suitable for the search. Omitting them can misrepresent the application's total work. 4. No. Surname order does not establish identifier order, so it does not support the eliminations required for binary search by identifier. 5. No. It may stop at any matching midpoint. Finding the first occurrence requires an adapted algorithm or another suitable approach. 6. It links the algorithm to the input, workload and required result, compares an alternative, and states a relevant limitation or assumption.

## Revision checklist

- I can choose between linear and binary search for a stated situation.
- I can explain why ordering must match the search key.
- I can consider collection size and the expected number of lookups.
- I can include preparation and order-maintenance costs.
- I can explain how preserving original order affects preparation.
- I can distinguish any match, the first occurrence and all matches.
- I can connect inspection counts to a recommendation without inventing a timing ratio.
- I can justify my choice and explain a condition that could change it.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-6-suitability-search-algorithms.md)

[Revisit Best, worst and average cases](2-11-5-best-worst-average-cases-learn.md) · [Revision reference: sort suitability](../../ca102-intro-to-programming/2-11-common-algorithms/2-11-7-suitability-sort-algorithms.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), aspect 2.11.6, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, Topic 2.11, PDF pp. 21–22.

Developed from the shared Topic 2.11 resource. Scenarios, worked decisions and questions are original teaching material. Supplied timings are illustrative teaching examples, not measured benchmark results.
