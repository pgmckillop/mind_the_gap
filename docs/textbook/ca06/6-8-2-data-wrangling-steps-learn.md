---
title: 6.8.2 Data wrangling steps
description: Explain the purpose of structuring, cleaning, validating, enriching and outputting data through a connected worked example.
---

# 6.8.2 Data wrangling steps

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Data wrangling](6-8-1-data-wrangling-learn.md) for its definition, purpose and uses. Here, follow what each specified step contributes to preparing data.

## What you will learn

You will explain the purpose of each step named in **6.8.2**:

1. **Structure**.
2. **Clean**.
3. **Validate**.
4. **Enrich**.
5. **Output**.

You will distinguish the steps, explain how they work together and recognise why preparation must preserve meaning rather than manufacture apparently tidy results.

## Start with a problem

An activity centre receives a booking export. Its column names differ from those expected by the reporting system, some session codes contain unwanted spaces, a booking appears twice and a quantity exceeds the permitted limit.

Managers also want session names in the final report, but the booking export contains only session codes. Simply saving the file in a new format will not resolve these issues. Different preparation steps serve different purposes.

## The five steps at a glance

| Step | Main purpose | Question to ask |
|---|---|---|
| Structure | Organise data into a usable arrangement of fields and records. | Can the receiving process identify what each value represents? |
| Clean | Address errors and inconsistencies using justified rules and evidence. | Are avoidable defects or inconsistent representations present? |
| Validate | Check data against specified rules for acceptable values and relationships. | Does the prepared data meet the rules required for use? |
| Enrich | Add relevant information that makes the data more useful. | What additional, dependable context does the task need? |
| Output | Produce the prepared data in a form suitable for its destination. | Can the next process use the result correctly? |

This sequence is a useful organising model, not a claim that each step happens once and can never be revisited. Validation can identify a cleaning problem; enrichment can introduce new fields that need checking. Preserve source information where needed to investigate changes.

## A dataset to follow

!!! example "Worked example — establish the source and the rules"
    The export contains these rows. Spaces inside quotation marks are part of the supplied field value; the quotation marks themselves are display notation.

    | booking_ref | session | date | places |
    |---|---|---|---|
    | B501 | `" S104 "` | 06/12/2026 | `"3"` |
    | B501 | `" S104 "` | 06/12/2026 | `"3"` |
    | B502 | `"s205"` | 06/12/2026 | `"2"` |
    | B503 | `"S104"` | 06/12/2026 | `"9"` |

    The source documentation establishes:

    - Each booking reference identifies one booking, and the repeated B501 row is an accidental duplicate of that event.
    - Session codes are case-insensitive; their agreed representation is uppercase without surrounding spaces.
    - Dates use `DD/MM/YYYY`.
    - Quantities must be whole numbers from 1 through 6 inclusive.
    - The report needs one row per accepted booking, including the session name.

    These facts justify the preparation decisions below. Without them, apparent duplicates, ambiguous dates and changed letter case would need investigation rather than automatic correction.

## Structure

### Explanation

**Structuring** organises source data into a usable format. It establishes which values belong in which fields and how records are represented for processing.

This may involve mapping field names, separating combined values or arranging data into rows with defined columns. The target arrangement must suit the intended task.

!!! example "Worked example — define the target fields"
    | Source field | Target field | Intended representation |
    |---|---|---|
    | booking_ref | booking_id | Text identifier |
    | session | session_code | Text code |
    | date | session_date | Date interpreted using the documented source convention |
    | places | quantity | Whole-number quantity after suitable conversion and checks |

    The mapping tells the process what each source column means. It also distinguishes a quantity used in arithmetic from an identifier that should retain its text representation.

    Renaming `places` to `quantity` does not, on its own, prove that every value can be converted or meets the permitted range.

A well-structured dataset can still contain wrong values. Structure establishes an arrangement; later checks establish other aspects of usability.

## Clean

### Explanation

**Cleaning** addresses errors, unwanted duplication and inconsistencies. Changes should follow known rules or source evidence, rather than assumptions that every unusual value is wrong.

Examples include removing accidental surrounding spaces, standardising equivalent labels and resolving confirmed duplicate records. Some problems cannot be corrected automatically because the intended value is unknown.

!!! example "Worked example — apply supported cleaning rules"
    - Change `" S104 "` to `"S104"` because surrounding spaces are defined as insignificant.
    - Change `"s205"` to `"S205"` because codes are documented as case-insensitive with an uppercase output convention.
    - Retain one B501 record because the duplicate has been confirmed as the same booking.
    - Convert documented source dates to the shared representation `2026-12-06` and suitable quantity text to integer values.

    | booking_id | session_code | session_date | quantity |
    |---|---|---|---|
    | B501 | S104 | 2026-12-06 | 3 |
    | B502 | S205 | 2026-12-06 | 2 |
    | B503 | S104 | 2026-12-06 | 9 |

    The known representation problems and duplicate have been addressed. Quantity `9` remains visible for validation; there is no evidence that it should be replaced by another quantity.

Transformations such as date conversion can be part of preparing and cleaning a usable representation. The named steps describe purposes, and individual operations can support more than one purpose.

!!! warning "Common mistake — replace a rejected value with the nearest permitted value"
    Changing quantity `9` to `6` would invent a different booking. Flag the problem and seek evidence. Cleaning must not turn an unknown correction into an apparently confirmed fact.

## Validate

### Explanation

**Validation** checks whether data meets defined rules. Checks can examine required fields, types, ranges, formats, uniqueness and relationships where the task specifies them.

Validation identifies a mismatch; it does not necessarily supply the correct replacement. Accepted values may still be factually wrong.

!!! example "Worked example — check the prepared bookings"
    | Check | Result in this example | Consequence |
    |---|---|---|
    | Booking identifiers are present and unique | B501, B502 and B503 meet the rule after duplicate reconciliation. | Continue with further checks. |
    | Quantities are integers from 1 to 6 | B501 and B502 pass; B503 fails with 9. | Hold B503 for investigation. |
    | Session codes exist in the approved reference | S104 and S205 are recognised. | Records can be matched to reference details. |
    | Dates are valid calendar dates in the agreed representation | 2026-12-06 passes. | Continue, while retaining source interpretation evidence. |

    For this example, two accepted bookings proceed and B503 remains in a separate exception record. Its original value and reason for rejection are retained for review.

    A range-valid quantity of `3` is not proof that the customer actually requested three places. Verification against source evidence may be needed when factual accuracy is in doubt.

Do not silently omit failed records and then describe the output as the complete source dataset. State how exceptions affect coverage and what must happen before unresolved records can be included.

## Enrich

### Explanation

**Enrichment** adds relevant information to make prepared data more useful. It can combine records with dependable reference data or add appropriately derived information.

Adding a session name to a recognised code can make a report easier to interpret. Adding irrelevant fields increases complexity without necessarily helping the task.

!!! example "Worked example — add session names"
    Approved session reference:

    | session_code | session_name |
    |---|---|
    | S104 | Morning swim |
    | S205 | Climbing introduction |

    Match accepted records by `session_code`:

    | booking_id | session_code | session_date | quantity | session_name |
    |---|---|---|---|---|
    | B501 | S104 | 2026-12-06 | 3 | Morning swim |
    | B502 | S205 | 2026-12-06 | 2 | Climbing introduction |

    The code provides the agreed relationship. Matching by row position would be unsafe if the two collections were in different orders.

    Check that the reference supplies the intended single match. A missing match leaves enrichment unresolved; duplicate reference keys could create ambiguous or multiplied results.

!!! warning "Common mistake — added information must be trustworthy"
    Enrichment introduces another dependency. Outdated session details or an incorrect match can reduce quality. Check the reference's suitability and the resulting records rather than assuming more fields mean better data.

## Output

### Explanation

**Outputting** produces prepared data in the form required for its next use. This might be a file, a database load or another agreed interface. The destination determines fields, types, formats and how exceptions should be reported.

Output is the handover of prepared data, not necessarily the final analysis or visualisation. It should preserve the meaning established during earlier steps.

!!! example "Worked example — hand over usable records and exceptions"
    A receiving application expects a JSON array containing identifiers, codes, dates, integer quantities and names. An illustrative accepted-data output is:

    ```json
    [
      {
        "booking_id": "B501",
        "session_code": "S104",
        "session_date": "2026-12-06",
        "quantity": 3,
        "session_name": "Morning swim"
      },
      {
        "booking_id": "B502",
        "session_code": "S205",
        "session_date": "2026-12-06",
        "quantity": 2,
        "session_name": "Climbing introduction"
      }
    ]
    ```

    JSON represents these dates as strings; the receiving agreement defines how they are interpreted. Quantities are represented as numbers, not quoted text.

    A separate exception record identifies B503, its quantity `9` and the failed range rule. The handover notes identify one removed duplicate and explain that unresolved B503 is excluded from the accepted output.

    Before relying on the result, check that the destination can read it and that counts and values match the intended handover.

A correctly formed file can still contain inappropriate data. Output checks must address both the representation and the expected records.

## Reconcile what happened to the input

### Explanation

A preparation process should make changes and exceptions explainable. In this example:

| Outcome | Source rows represented |
|---|---|
| Accepted records B501 and B502 | 2 |
| Confirmed duplicate B501 removed from accepted processing | 1 |
| B503 held for investigation | 1 |
| **Total original rows accounted for** | **4** |

The accepted quantity total is `3 + 2 = 5` places. It is not a complete attendance total for all bookings until B503 has been resolved appropriately. The original four-row quantity sum is `17`, but it contains both a duplicate and an invalid quantity, so it is not a dependable report total.

Record counts alone are not proof of accuracy. They help identify unexplained losses or multiplication, while value and meaning checks address different questions.

## The steps can be revisited

A failed validation might reveal a missed cleaning rule. Enrichment may introduce a new value needing validation. A failed destination import may reveal that output fields were structured incorrectly.

Repeat the relevant work with evidence, retaining useful source records and change information. Do not keep changing values until checks happen to pass. The purpose is data suitable for a defined task, with unresolved issues visible.

## Your turn

!!! question "Your turn — follow the five steps"
    A college receives equipment-loan records:

    | loan_ref | item | borrowed | count |
    |---|---|---|---|
    | L101 | `" EQ07 "` | 06/12/2026 | `"2"` |
    | L101 | `" EQ07 "` | 06/12/2026 | `"2"` |
    | L102 | `"eq09"` | 06/12/2026 | `"7"` |
    | L103 | `"EQ09"` | 06/12/2026 | `"1"` |

    The source confirms that repeated L101 is an accidental duplicate, codes are case-insensitive, dates use `DD/MM/YYYY`, and quantities must be integers from 1 to 5. Approved reference data maps EQ07 to “Camera” and EQ09 to “Tripod”.

    **A. Structure:** propose target field names and suitable representations.

    **B. Clean:** identify justified changes. Explain why changing quantity `7` to `5` would be inappropriate.

    **C. Validate:** state checks, identify the record needing investigation and describe how it should be retained.

    **D. Enrich:** add equipment names to accepted records using the correct relationship.

    **E. Output:** describe the accepted output and exception information. Reconcile all four source rows and calculate the accepted quantity total.

??? success "Check your answer — wrangling steps"
    **A. Structure:** use fields such as `loan_id` and `equipment_code` as text, `borrowed_date` as a properly interpreted date and `quantity` as an integer after conversion and checking.

    **B. Clean:** trim insignificant surrounding spaces, standardise codes to EQ07/EQ09, convert dates using the known source format, convert suitable quantity text and reconcile the confirmed L101 duplicate. Replacing `7` with `5` invents a quantity without source evidence.

    **C. Validate:** check identifiers, quantity type and inclusive range, recognised equipment codes and dates. L102 fails the quantity rule. Hold its original data with a recorded reason for investigation rather than silently discard it.

    **D. Enriched accepted records:**

    | loan_id | equipment_code | borrowed_date | quantity | equipment_name |
    |---|---|---|---|---|
    | L101 | EQ07 | 2026-12-06 | 2 | Camera |
    | L103 | EQ09 | 2026-12-06 | 1 | Tripod |

    Match by equipment code, not row position.

    **E. Output:** produce the agreed destination format with these two accepted records, plus clear exception information for L102 and a record of the removed duplicate. Two accepted rows, one duplicate and one held row account for the four source rows. The accepted quantity total is **3**; it excludes unresolved L102 and must be described accordingly.

## Check your understanding

1. What does structuring establish that cleaning alone does not?
2. Why must cleaning changes be justified?
3. What is the difference between detecting an invalid value and knowing its correction?
4. What makes enrichment useful rather than merely additional?
5. Why should output checks include the receiving system's expectations?
6. Why are the steps not always a single irreversible sequence?

??? success "Check your answer — understanding questions"
    1. The usable arrangement and meanings of fields and records for the task.
    2. An unusual value may be legitimate; unsupported changes can destroy information or invent facts.
    3. A rule can identify a mismatch without establishing the intended replacement. Source evidence or investigation may be necessary.
    4. It adds relevant, dependable information using an appropriate match or derivation and supports the intended use.
    5. A file can be readable in general but use fields, types or formats that the destination does not interpret correctly.
    6. Later checks can reveal earlier problems, while newly added or transformed information may need further validation.

## Revision checklist

- I can name the five steps in the specification.
- I can explain each step's distinct purpose.
- I can map source fields into a usable structure.
- I can justify cleaning without guessing unknown corrections.
- I can explain the limits of validation.
- I can enrich records using relevant, dependable reference data.
- I can describe output in terms of the receiving task.
- I can account for duplicates, accepted records and unresolved exceptions.
- I can explain why a preparation process may revisit earlier steps.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

[Revisit Data wrangling](6-8-1-data-wrangling-learn.md) · [Related textbook page: Interrelationships](6-7-6-interrelationships-learn.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.8.2, printed p. 33, PDF p. 42.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.8.2.

The specification establishes the five steps; the depth guide clarifies their purposes. Datasets, output examples and questions are original teaching material, not official assessment questions. Preparation decisions rely on the explicitly supplied source rules and do not imply that all datasets permit the same transformations.
