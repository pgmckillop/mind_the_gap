---
title: 2.9.7 Judging the suitability of an algorithm
description: Evaluate whether an algorithm meets requirements, balancing time and storage efficiency, appropriate data choices, presentation and maintainability.
---

# 2.9.7 Judging the suitability of an algorithm

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-7-1-judgements-suitablility.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Use evidence from the algorithm and the scenario. A judgement should explain why a choice is suitable, where it is limited and what matters most for the stated task.

## What you will learn

You will make judgements about an algorithm's suitability, addressing **2.9.7**. Consider all the specified criteria:

- Meeting requirements.
- Efficient use of storage and execution time.
- Appropriate data structures and data types.
- Appropriate variables and constants.
- Presentation.
- Maintainability.

This aspect brings earlier design considerations together. It does not ask you to declare one algorithm universally best or to list advantages without connecting them to a task.

## Start with a problem

Two functions calculate a booking total. One is short but silently omits cancelled bookings even when the report requires every booking. The other includes all required records but stores an unnecessary second list of calculated fees.

Which is suitable? The first fails the stated purpose, despite its compact appearance. The second may meet the purpose but could be improved. Correctness, efficiency and maintainability need distinct evidence before an overall judgement can be made.

## Begin with the requirements

### Explanation

An algorithm is suitable only in relation to what it must do and the conditions under which it must operate. Establish expected inputs, outputs, rules and constraints before evaluating its design.

| Requirement question                  | Example                                                                              |
| ------------------------------------- | ------------------------------------------------------------------------------------ |
| What must be produced?                | The total fee for confirmed bookings only.                                           |
| Which rules apply?                    | Each confirmed place costs 800 pence.                                                |
| What inputs are permitted?            | Records contain a Boolean confirmation flag and a positive integer quantity.         |
| What happens for no relevant records? | Return zero when the list is empty or no booking is confirmed.                       |
| Does order matter?                    | A first-match search must return the first matching record in the supplied sequence. |
| What operating limits apply?          | A stated completion deadline and auxiliary-memory allowance.                         |
| What changes are expected?            | The rate is supplied for the batch and may differ between batches.                   |

Do not invent a missing requirement to justify a preferred solution. Identify an assumption and explain how a different requirement would affect the judgement.

!!! warning "Common mistake — efficient but incorrect is good enough"
Omitting required records can save time and memory while producing the wrong answer. Establish required behaviour before praising a saving.

## Use a complete evaluation framework

### Explanation

| Criterion               | Evidence to examine                                                   | What a developed judgement explains                                               |
| ----------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Requirements            | Inputs, decisions, calculations, outputs and relevant tests           | Whether the required outcomes are produced, including relevant alternative cases. |
| Execution time          | Repetition, searches, unnecessary work and representative timings     | Which actions dominate work and whether the expected workload is feasible.        |
| Storage                 | Input, auxiliary collections, copies and retained intermediate values | What additional storage is needed and whether it is justified.                    |
| Data structures         | Lists, arrays, dictionaries and their operations                      | How the organisation supports the task's access, order and update needs.          |
| Data types              | Representations of quantities, identifiers, money and flags           | Whether values and operations have appropriate meaning and range.                 |
| Variables and constants | Changing state, fixed values, scope and names                         | Whether each value has an appropriate role and source.                            |
| Presentation            | Naming, layout, indentation and line length                           | How readily a reader can recognise structure and purpose.                         |
| Maintainability         | Localised rules, understandable structure and repeated logic          | How safely and easily a developer can correct or adapt the solution.              |

These criteria interact. A dictionary index can improve repeated lookups but add storage and update work. A named rate can make pricing easier to change without improving the number of loop iterations.

## Worked evaluation: a booking total

!!! example "Worked example — establish the task"
The algorithm must return the total fee in pence for confirmed bookings. Each record has `confirmed` as a Boolean and `quantity` as a valid positive integer. The caller supplies one integer rate in pence for the batch.

    Empty input or no confirmed records must return zero. Individual booking fees are not required after the total is calculated. The function is a calculation component; it does not validate raw form input, save bookings or display a report.

### Candidate A

```python
def calc(b, p):
    values = []
    for x in b:
        if x["confirmed"]:
            values.append(x["quantity"] * p)
    return sum(values)
```

This checks every record, stores each confirmed fee in an additional list and then sums that list. It can meet the stated calculation requirement, but the names reveal little and the intermediate collection is unnecessary when only the total is needed.

### Candidate B

```python
def calculate_confirmed_total_pence(bookings, price_per_place_pence):
    total_pence = 0

    for booking in bookings:
        if booking["confirmed"]:
            total_pence += booking["quantity"] * price_per_place_pence

    return total_pence
```

This combines selection, calculation and accumulation in one pass over the input, without retaining individual fees.

!!! example "Worked example — check the behaviour"
`python
    bookings = [
        {"confirmed": True, "quantity": 2},
        {"confirmed": False, "quantity": 4},
        {"confirmed": True, "quantity": 1},
    ]
    `

    At 800 pence per place, the required total is `(2 + 1) × 800 = 2400` pence. The unconfirmed booking contributes nothing.

    | Input case | Expected total |
    |---|---|
    | The three supplied records | 2400 |
    | Empty list | 0 |
    | One unconfirmed booking for four places | 0 |
    | One confirmed booking for one place | 800 |

    Both candidates produce these expected results. This supports their behaviour for the selected valid cases, not for arbitrary missing fields or unsuitable input types.

### Compare execution time and storage

Both candidates visit every supplied record. Candidate A also constructs a list of confirmed fees and traverses that list to sum it. Candidate B updates a running total during the original traversal.

For 1,000 records with 200 confirmed bookings, both perform 1,000 confirmation checks and 200 fee calculations. Candidate A additionally retains 200 intermediate fee values and sums that collection afterwards. Candidate B avoids that collection and later traversal.

This is a reasoned comparison of work and retained data, not an exact benchmark. Python's built-in operations and execution overheads can affect actual timing. Measure if a particular time limit matters.

### Judge data structures and types

A list suits this supplied sequence of records because every record must be examined. A dictionary keyed by identifier would not eliminate that full traversal when the task is to total all confirmed bookings. Building an extra index solely for this calculation adds work and storage without an evident benefit.

Each record's named fields make confirmation and quantity available together. The Boolean flag expresses a two-state decision. Integer quantities express whole places. Integer pence allow the multiplication and addition in this example without fractional currency values.

This does not establish that every money calculation can ignore rounding. Discounts or conversions producing fractional pence need an explicit rule. Identifiers also need their own representation: a code such as `"00127"` may need to remain text so leading zeros are preserved.

### Judge variables and constants

`total_pence` is a variable because it changes as accepted fees are added. `booking` refers to the current record during iteration. `price_per_place_pence` is a parameter supplied once for the batch, remaining unchanged during this calculation.

A value fixed by a rule should not be scattered as unexplained literals throughout the code. A meaningful named constant can centralise a genuinely fixed value. A configurable rate, however, may be better supplied as a parameter or configuration value rather than falsely treated as permanently fixed.

In Python, uppercase naming can indicate an intended constant; ordinary assignment does not enforce immutability. The important judgement concerns its role and management, not just the capital letters.

### Judge presentation and maintainability

Candidate B's names identify the record collection, rate, unit and result. Blank lines separate preparation, iteration and return. The calculation has one clear responsibility, making it easier to review and test.

A new rate can be supplied without editing the loop. A changed eligibility rule would require reviewing the condition and tests. Clear presentation supports that work but does not guarantee that every future change will be simple.

!!! example "Worked example — an overall judgement"
“Candidate B is more suitable for the stated total-only calculation. Both candidates meet the selected behaviour checks, but B avoids storing individual fees that are not needed later and avoids traversing a separate fee collection. Its descriptive names and clear accumulator make the rule easier to review and maintain. The list remains appropriate because every booking must be considered; an additional keyed index would not remove that work. The conclusion assumes valid records and a fixed per-batch rate. Actual execution time should be measured if a deadline must be demonstrated.”

    The judgement connects evidence to the task, compares an alternative and states limitations. It does not claim that shorter code, fewer collections or a specific style is always best.

## A different requirement can change the judgement

If a report must show every individual confirmed fee as well as their total, retaining those results can be justified. Candidate A's intermediate list would then need to be evaluated against that changed output requirement, including whether it retains enough information to associate each fee with its booking.

Similarly, repeated retrieval by unique identifier could justify a dictionary elsewhere in the application. That does not make a dictionary automatically preferable for a full-collection total.

!!! warning "Common mistake — reuse a recommendation without its conditions"
“Use a running total” depends on not needing all intermediate results later. “Use a dictionary” depends on operations that benefit from key access. Include the conditions in the judgement.

## Weigh measured evidence against constraints

!!! example "Worked example — a feasible choice is more than the fastest result"
Two correct implementations are tested on the same representative workload. These figures are **illustrative supplied measurements**, not benchmark results produced for this page.

    | Implementation | Observed execution time | Peak auxiliary storage |
    |---|---|---|
    | X | 8 ms | 20 KB |
    | Y | 5 ms | 80 KB |

    The requirement allows at most 10 ms and 40 KB of auxiliary storage.

    X meets both supplied limits. Y is faster in this observation but exceeds the storage allowance. X is therefore the feasible candidate from these two under the supplied evidence.

    Repeat measurements and examine relevant input sizes before generalising. Presentation and maintainability still matter, but they do not make an implementation that exceeds a mandatory limit compliant.

Where evidence is missing, state the gap. “The algorithm avoids an intermediate list” is supportable from the code. “It meets the device's memory allowance” needs an appropriate measurement or justified estimate of the relevant footprint.

## Write an evaluative answer

Use a connected explanation rather than a checklist of unexplained adjectives:

1. **State the judgement:** suitable, unsuitable or suitable under stated conditions.
2. **Identify evidence:** quote or describe the relevant action, representation or result.
3. **Explain its consequence:** connect it to the requirement, time, memory or maintainability.
4. **Weigh an alternative:** identify a relevant benefit or cost.
5. **Qualify the conclusion:** state assumptions, limits or further checks.

For example, “It is readable” is a description. “The name `total_pence` identifies both role and unit, making it easier to check that the accumulator is used consistently” explains the evidence and its effect.

## Your turn

!!! question "Your turn — judge an algorithm"
The function below should return the fee in pence for confirmed bookings only. Inputs follow the worked example's valid-record assumptions. Only the final total is needed.

    ```python
    def total_cost(records):
        total = 0
        for record in records:
            total += record["quantity"] * 800
        return total
    ```

    **A. Requirements:** use the three-record example to predict its result. Compare that result with the required total and identify the cause of the mismatch.

    **B. Correction and data choices:** correct the function. Explain why a list, Boolean confirmation flag and integer pence are suitable under these assumptions.

    **C. Rate management:** the rate will vary between batches. Improve how the rate is supplied and explain the maintainability benefit.

    **D. Efficiency and presentation:** identify the working storage your version needs, explain its traversal and improve names and layout where useful. Do not invent an exact time or byte count.

    **E. Overall judgement:** write a short evaluative paragraph explaining whether your corrected version is suitable. Include evidence, a comparison and a limitation.

??? success "Check your answer — algorithm evaluation"
**A. Mismatch:** the supplied function returns `5600` pence because it includes all seven places, including the four unconfirmed places. The required total is `2400`. Missing selection is a correctness fault; reasonable execution time cannot compensate for it.

    **B and C. One corrected version:**

    ```python
    def confirmed_fee_pence(bookings, price_per_place_pence):
        total_pence = 0

        for booking in bookings:
            if booking["confirmed"]:
                total_pence += booking["quantity"] * price_per_place_pence

        return total_pence
    ```

    Supply `800` as the rate for the worked batch. The list supports visiting each record, the Boolean controls inclusion and integer pence support the stated whole-place calculation. Passing the rate makes a batch change possible without editing the calculation. Raw-input validation remains outside the stated component contract.

    **D. Efficiency and presentation:** the function visits each record and retains a running total rather than an extra collection of fees. The input and execution state still occupy memory. Names identify the collection, current record, rate and currency unit; layout separates setup, processing and result.

    **E. Possible judgement:** “The corrected function suits this calculation because it includes only confirmed quantities and returns the required total of 2400 pence for the worked records. A running accumulator avoids retaining unnecessary individual fees, while the supplied rate and meaningful names make price changes easier to manage than an embedded value. A separate fee list might be justified if later reporting needed individual results, but the current task does not. This judgement assumes valid records; additional validation and representative measurements would be needed for broader input or strict operating constraints.”

## Check your understanding

1. Why must requirements be established before evaluating efficiency?
2. Why might a structure suitable for identifier lookup be unnecessary for a total across every record?
3. How do data types affect suitability?
4. When might a parameter be more appropriate than a fixed named value?
5. How do presentation and maintainability differ?
6. Why should an overall judgement include limitations?

??? success "Check your answer — understanding questions" 1. An efficient process can still produce an incorrect or incomplete result. Requirements define what success means. 2. A total still requires examining the relevant collection; an extra index does not automatically remove that traversal and adds storage and preparation. 3. They determine which values and operations can be represented appropriately, including whole quantities, flags, identifiers and currency units. 4. When the value legitimately varies between calls or batches rather than being fixed by the algorithm's rule. 5. Presentation concerns how code is expressed and laid out; maintainability concerns how readily it can be corrected or adapted. Clear presentation supports maintainability but is not its only factor. 6. Suitability depends on assumptions, workload and evidence. Limits prevent a conditional conclusion from being presented as universal.

## Revision checklist

- I can judge whether an algorithm meets stated requirements.
- I can explain execution-time and storage implications using evidence.
- I can evaluate data structures against required operations.
- I can judge the suitability of data types, variables and constants.
- I can distinguish a configurable parameter from a genuinely fixed value.
- I can explain presentation and maintainability benefits concretely.
- I can compare alternatives without ignoring mandatory constraints.
- I can make a balanced overall judgement with assumptions and limitations.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-7-1-judgements-suitablility.md)

[Revision reference: suitability examples](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-7-2-examples.md) · [Revisit Selection of data structures](2-9-3-selection-of-data-structures-learn.md) · [Revisit Readability conventions](2-9-6-impact-of-conventions-on-readability-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.9.7, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.9.7.

The specification establishes the evaluation criteria; the depth guide clarifies informed overall judgement. Scenarios, code and questions are original teaching material, not official assessment questions. Timing and storage figures are illustrative supplied evidence, not measured benchmark results.
