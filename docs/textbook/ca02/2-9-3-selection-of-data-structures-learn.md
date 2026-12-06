---
title: 2.9.3 Selection of data structures
description: Select lists, arrays and dictionaries to suit required operations, balancing execution time and memory use.
---

# 2.9.3 Selection of data structures

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-3-select-structures.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    This page evaluates choices rather than treating one structure as universally best. Connect each recommendation to the operations, data and constraints in the question.

## What you will learn

You will determine suitable data structures to support:

- **Efficiency of execution time**.
- **Efficient use of memory**.

This addresses **2.9.3**. Examples use the **lists, arrays and dictionaries** named in Topic 2.3. You will consider access, searching, updates, storage representation and the cost of preparing additional structures. Big O notation is not needed for the explanations here.

## Start with a problem

An activity centre stores participant identifiers and names. A receptionist repeatedly needs a participant's name from their identifier. A reporting process also needs to visit every participant.

A list can hold the records, but searching from the beginning for each identifier may inspect many records. A dictionary can associate identifiers directly with records, but organising that lookup has storage and maintenance costs.

The appropriate choice depends on what the application does most often and which limits it must satisfy.

## Start with the operations

### Explanation

A **data structure** organises data so that particular operations can be performed. Selection should start with the requirement, not with a favourite programming feature.

| Question                                  | Why it matters                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------------- |
| What information must be retained?        | A compact structure is unsuitable if it loses required fields or relationships. |
| Is data accessed by position or by a key? | A known index and an identifier lookup are different access requirements.       |
| Must records be processed in an order?    | The structure must represent or support the required order.                     |
| Are duplicates meaningful?                | Repeated values may need to remain separate rather than be overwritten.         |
| How much data is expected?                | Small overheads can matter when many elements are stored.                       |
| Which operations are frequent?            | Repeated searches, insertions and full scans favour different arrangements.     |
| How often does the data change?           | Additional lookup structures must remain consistent with changes.               |
| What memory and response limits apply?    | The complete arrangement must meet both constraints.                            |

For example, a booking identifier is a **key** when it identifies the record to retrieve. An index is a position, such as item `2` in a sequence. A large identifier such as `900001` need not imply a collection with 900,002 positions.

## Compare the structures

### Explanation

| Structure  | Useful characteristics                                                                                                | Costs and conditions to consider                                                                                                   |
| ---------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| List       | Represents a sequence; supports positional processing and repeated values. A Python list can grow as items are added. | Searching by a field may require a scan. Inserting or deleting near the beginning of a Python list requires later entries to move. |
| Array      | Supports indexed access; a typed array can store many values of one supported type compactly.                         | Representation, capacity and resizing depend on the language and implementation. Finding an unknown value still needs a search.    |
| Dictionary | Associates unique keys with values; useful for repeated retrieval by identifier.                                      | Stores key–value relationships and lookup organisation. Duplicate keys do not preserve multiple separate values automatically.     |

Lists and arrays are implemented differently across languages. Python's built-in list is itself implemented using a resizable array of references; it should not be described as a linked list. The examples below distinguish a Python list from a typed array, rather than claim that every language draws the same distinction.

!!! warning "Common mistake — an array is always fixed-size"
Some languages provide fixed-size arrays; other array facilities can resize. State the implementation when capacity or resizing affects the decision.

## Execution time: access by position or search by value?

### Explanation

If the required position is known, indexed access avoids scanning earlier items. If only a name or identifier is known, a sequence does not automatically reveal its position.

!!! example "Worked example — a known index is not a key lookup"
`python
    names = ["Asha", "Ben", "Chloe"]
    print(names[2])
    `

    Output: `Chloe`.

    The program already knows the required position. If asked whether `"Chloe"` is present without knowing its position, an ordinary sequential search compares values until it finds a match or reaches the end.

    Choosing an indexed structure does not make every kind of search a direct positional access.

An ordered array can support binary search when its ordering matches the search key. That can reduce inspections, but ordering and maintaining the array also take work. A dictionary is another candidate when direct retrieval by unique key is the central task.

## Dictionaries for repeated identifier lookup

!!! example "Worked example — compare a scan with a keyed lookup"

````python
participants = [
{"id": "P104", "name": "Asha"},
{"id": "P205", "name": "Ben"},
{"id": "P309", "name": "Chloe"},
]

    def find_by_scan(records, target_id):
        for record in records:
            if record["id"] == target_id:
                return record
        return None

    by_id = {record["id"]: record for record in participants}

    print(find_by_scan(participants, "P309")["name"])
    print(by_id["P309"]["name"])
    ```

    Both lines print `Chloe`. The scan inspects three identifiers for this target. The dictionary retrieves the associated record by key without the application writing a scan through every record.

    **Recommendation:** a dictionary is a useful candidate for many lookups by unique participant identifier.

    **Trade-off:** creating `by_id` processes the original records and adds dictionary storage. If only one lookup in a short list is needed, the scan may be sufficient and avoid that preparation.

    **Assumption:** identifiers are unique. If repeated identifiers occur, the dictionary construction retains one value for each key rather than preserving every conflicting record.

Dictionary lookup is designed to make typical key retrieval efficient, but it should not be described as having an exact guaranteed execution time for every input. Actual timings depend on the implementation, keys, data size and environment.

### An extra index is not free

In this example, dictionary values refer to the same record objects already in the list. Building the dictionary does not independently copy every record's contents. It still adds key associations and lookup storage.

Maintaining two arrangements also introduces consistency work. If a record is removed from the list but remains in the dictionary, the application has conflicting views. If an identifier changes, its dictionary key must be updated appropriately; changing the record field alone does not rename the key.

!!! warning "Common mistake — a dictionary removes all ordering requirements"
A Python dictionary preserves insertion order, but that is not automatically alphabetical, chronological or identifier order. A requirement for sorted reporting still needs a suitable ordering process.

## Arrays for compact numeric storage

### Explanation

A typed array stores values using a specified element representation. It can be a useful candidate when a large collection contains values of a supported type and indexed numeric processing is required.

A Python list provides flexibility by holding references to objects. That flexibility has storage costs. A typed numeric array can avoid some of that per-value object representation, although exact memory use must be checked for the selected environment.

!!! example "Worked example — represent a batch of readings"
```python
from array import array

    readings = array("i", [18, 21, 19, 23])
    print(readings[2])
    print(sum(readings))
    print(len(readings) * readings.itemsize)
    ```

    The first outputs are `19` and `81`. The final expression reports the bytes occupied by the stored element values, based on this array's element size.

    It does **not** report the complete memory used by the Python program or even all overhead associated with the array object. The exact element size is obtained from `itemsize` rather than assumed.

    **Recommendation:** investigate a typed array for a large collection of compatible integer readings when compact storage matters.

    **Limitation:** the chosen type must represent the permitted range. The array cannot freely hold arbitrary names and records as a Python list can.

Compact storage does not guarantee that every operation will execute faster. A different representation can introduce conversion or processing costs. Evaluate the operations that the application actually performs.

## Lists for ordered, changing collections

!!! example "Worked example — preserve an arrival sequence"
Reception records names in arrival order. Repeated names are permitted, and staff usually process the complete short list from beginning to end.

    ```python
    arrivals = ["Asha", "Ben", "Asha"]
    arrivals.append("Chloe")
    for name in arrivals:
        print(name)
    ```

    Output is `Asha`, `Ben`, `Asha`, `Chloe`, each on a separate line.

    **Recommendation:** a list suits the sequence and preserves repeated arrivals. Appending supports new arrivals at the end.

    **Alternative:** a dictionary keyed only by name would not preserve two separate entries for `"Asha"`. A dictionary with unique arrival identifiers could represent them, but adds an identifier relationship that this small sequential task may not require.

    **Limitation:** repeatedly searching a large arrival list by a field or inserting at its beginning may make another arrangement worth considering.

## Evaluate time and memory together

### Explanation

Avoid reducing the decision to “fastest” or “smallest”. A structure must first represent the required information correctly and then meet relevant operating constraints.

| Choice                                               | Possible execution-time effect                                 | Possible memory effect                                                                    |
| ---------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Add a dictionary index to a list                     | Speeds typical repeated key lookups after construction.        | Adds lookup storage while retaining the original list.                                    |
| Keep only one necessary representation               | Avoids maintaining redundant arrangements.                     | Can reduce storage, provided required order and operations remain supported.              |
| Use a typed numeric array                            | Supports indexed processing in a consistent representation.    | Can store compatible numeric values more compactly than a list of Python integer objects. |
| Reserve many unused positions for sparse identifiers | Offers direct indexing if identifiers are mapped to positions. | May waste substantial space on unused positions.                                          |

!!! example "Worked example — sparse identifiers"
There are only three records, with identifiers `101`, `50000` and `900001`. Using each identifier as a list index would require at least **900,002 positions**, including position zero.

    A dictionary can associate those three keys with their records without allocating one sequence position for every intervening number. It still has its own overhead, but avoids a mostly unused positional collection.

    The reason is the mismatch between the number of records and the identifier range. It is not a claim that dictionaries always occupy less memory than lists.

### Use evidence carefully

For an important decision, compare representative inputs and operations in the intended environment. Include construction and update work when they are part of the task. Repeat timings where appropriate and state what the memory measurement includes.

Do not compare one structure's element payload with another structure's complete memory footprint. A shallow object measurement may omit referenced records or values. Exact byte totals are implementation-dependent, so a classroom estimate must state its assumptions.

## Build a justified selection

A developed answer should include:

1. The required information and operations.
2. A proposed structure and the behaviour that makes it suitable.
3. Its effect on execution time and memory.
4. A plausible alternative and a relevant limitation or check.

For example: “A dictionary keyed by participant identifier suits repeated lookups because records can be retrieved by key rather than repeatedly scanning the list. It requires lookup storage and construction work, so a scan may be preferable for one small lookup. If an additional list is retained for reporting, both arrangements must be kept consistent.”

## Your turn

!!! question "Your turn — select and justify"
Recommend a list, an appropriate array or a dictionary for each situation. Explain both execution-time and memory considerations, and state one condition to check.

    **A. Arrival register:** a small collection must preserve arrival order and repeated names. New entries are added at the end, and staff read the whole collection.

    **B. Identifier lookup:** a large collection has unique identifiers and receives many lookups by identifier. Sorted output is not required for the lookup task.

    **C. Sensor values:** a large batch contains only whole-number readings. Indexed access is needed and memory is constrained.

    **D. One-off search:** a short unsorted list already exists and only one identifier lookup is required. Is building another structure necessarily worthwhile?

    **E. Find the flaw:** a developer retains a list of records and builds a dictionary referring to them. They say: “Every record has been copied, so memory use has exactly doubled.” Evaluate the claim.

??? success "Check your answer — structure choices"
**A. List:** preserves sequence and repeated values, and supports appending. A full scan matches the work already required. It avoids an unnecessary keyed arrangement, though the list still has storage overhead. Check expected size and whether frequent insertions elsewhere are needed.

    **B. Dictionary:** associates each unique identifier with its record and supports efficient typical repeated key retrieval. It uses storage for keys, values and lookup organisation, and must be built and maintained. Check identifier uniqueness and actual workload requirements.

    **C. Typed array:** is a useful candidate for compatible numeric values and indexed access, with potentially compact element storage. Check the permitted numeric range, chosen element representation and performance of the intended processing. The payload size alone is not the complete memory footprint.

    **D. Not necessarily:** scanning the supplied short list avoids constructing and storing a second arrangement. A dictionary may be useful if repeated lookup becomes a requirement, but that is a different workload.

    **E. The claim is unsupported:** in the worked construction, dictionary values reference existing records rather than independently copying their contents. Extra dictionary storage is still required. Total memory depends on what is shared, the overheads and the measurement boundary; exact doubling cannot be assumed.

## Check your understanding

1. Why should structure selection begin with the required operations?
2. How does access by known index differ from searching for a record by key?
3. Why might a dictionary be useful for repeated identifier lookup?
4. Why can a typed array save storage for compatible numeric values?
5. Why is a dictionary keyed by name insufficient for preserving repeated arrivals with the same name?
6. What costs should be considered before adding another lookup structure?

??? success "Check your answer — understanding questions" 1. Structures support different operations and representations. Suitability depends on what the application must do and retain. 2. A known index identifies a position directly. A key lookup identifies the record through an association; a plain sequence may need searching to find its position. 3. It maps unique identifiers to records, avoiding an application-level sequential scan for each lookup. 4. A specified element representation can avoid some object and reference overhead associated with a Python list of integers. Actual storage remains implementation-dependent. 5. Dictionary keys are unique, so assigning another value to the same name does not create a separate entry for that key. 6. Construction time, extra memory, update consistency and whether repeated use justifies those costs.

## Revision checklist

- I can connect a structure to required access, search and update operations.
- I can compare lists, arrays and dictionaries without claiming one is always best.
- I can distinguish known-index access from searching by a field.
- I can explain the value and cost of a dictionary lookup arrangement.
- I can explain why duplicates and required order affect selection.
- I can discuss compact numeric representation and its limits.
- I can consider construction, updates and redundant storage.
- I can justify a selection using both execution time and memory.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-3-select-structures.md)

[Revisit Order of operations](2-9-2-order-of-operations-learn.md) · [Revision reference: ordering actions for efficiency](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-4-determine-order.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.9.3, printed p. 17, PDF p. 26; named structures in 2.3.1, printed p. 13, PDF p. 22.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.9.3.

The specification establishes scope: selecting data structures for efficient execution time and memory use. Examples, scenarios and questions are original teaching material, not official assessment questions. Python-specific implementation details are explanatory context; no exact memory or timing results are asserted without measurement.
````
