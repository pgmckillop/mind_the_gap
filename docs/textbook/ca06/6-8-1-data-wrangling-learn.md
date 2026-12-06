---
title: 6.8.1 Data wrangling
description: Define data wrangling and explain why and when raw data needs cleaning, transformation and organisation before analysis or further processing.
---

# 6.8.1 Data wrangling

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    This page covers the definition, purpose and uses of wrangling in **6.8.1**. The individual steps—structure, clean, validate, enrich and output—are developed in **6.8.2**.

## What you will learn

You will:

- Define data wrangling.
- Explain why raw data may not be ready for its intended use.
- Explain how cleaning, transforming and organising data prepare it for analysis or further processing.
- Recognise situations in which wrangling is needed.
- Explain the limits of what preparation can establish about data quality.

## Start with a problem

An activity centre receives booking files from two systems. One records dates as `DD/MM/YYYY`, the other as `YYYY-MM-DD`. Session names vary in capitalisation and spacing. Quantities are stored as text, and one booking appears twice.

Managers want attendance totals by session and date. Directly combining the files could split one session into several groups, count a booking twice or interpret dates incorrectly.

Before producing the report, the developer must prepare the records in a consistent, usable form while preserving their meaning. This is data wrangling.

## What is data wrangling?

### Explanation

**Data wrangling** is the process of cleaning, transforming and organising raw data so that it is suitable for analysis or further processing.

**Raw data** is data as obtained from its source, before the preparation required for the current task. It may already have been processed elsewhere; “raw” does not necessarily mean that nobody has ever handled it.

| Part of the definition | What it means | Example |
|---|---|---|
| Cleaning | Address errors, inconsistencies and unsuitable entries using justified rules and evidence. | Remove accidental surrounding spaces from a session label where they have no meaning. |
| Transforming | Change representation, format or structure without unintentionally changing meaning. | Convert a known date format into an agreed common representation. |
| Organising | Arrange fields and records so that the intended processing can use them. | Put booking identifiers, session codes, dates and quantities into consistent fields. |

Wrangling is broader than correcting spelling mistakes. It can involve reconciling sources, interpreting representations and preparing a structure that a receiving system expects.

!!! warning "Common mistake — wrangling means changing data until it looks tidy"
    Preparation must serve a defined purpose and preserve important meaning. A visually consistent dataset can still contain incorrect dates, missing records or unsuitable assumptions.

## Why is it needed?

### Explanation

Analysis and applications depend on the data supplied to them. A correct calculation can produce a misleading answer if records are duplicated, quantities are misinterpreted or categories that mean the same thing are treated as different.

| Problem in source data | Possible effect without preparation | Purpose of wrangling |
|---|---|---|
| Different field names | Records cannot be combined reliably. | Map fields to an agreed structure. |
| Inconsistent category labels | One category appears as several groups. | Apply an evidence-based common representation. |
| Numeric values stored as text | Numeric processing fails or behaves differently from the intention. | Convert appropriate values after checking their meaning. |
| Different units | Incompatible values are combined. | Convert understood units consistently. |
| Suspected duplicate events | Counts or totals may be inflated. | Identify and investigate duplication using an appropriate rule. |
| Missing or ambiguous values | A result may be incomplete or based on a guess. | Identify the gap and decide how it can be handled for the task. |

The intended use determines what preparation is suitable. A report showing totals needs different information from a system that must preserve the full text of each customer message.

## Worked example: prepare booking records

!!! example "Worked example — understand the input before changing it"
    The source documentation confirms that both rows below represent the **same booking**. Source A uses `DD/MM/YYYY`; source B uses `YYYY-MM-DD`. Session code `S104` identifies the morning swim session.

    | Source | Booking identifier | Session | Date | Quantity |
    |---|---|---|---|---|
    | A | `B501` | ` Morning Swim ` | `06/12/2026` | `"3"` |
    | B | `B501` | `S104` | `2026-12-06` | `3` |

    The quotation marks around the first quantity indicate text in this illustration, not part of the quantity itself.

### Explain the preparation

- Map the source fields into one agreed set of booking fields.
- Use the documented mapping from the session name to `S104`.
- Interpret each date using its known source format and represent both as `2026-12-06`.
- Convert the textual quantity to integer `3`, checking that it meets the booking rule.
- Reconcile the two rows as one booking because the source evidence and identifier establish that they describe the same event.

A suitable prepared record for this reporting task is:

| Booking identifier | Session code | Session date | Quantity |
|---|---|---|---|
| `B501` | `S104` | `2026-12-06` | 3 |

The prepared record supports grouping by session and date and summing quantities. Without reconciliation, adding the two source rows would count six places even though the booking is for three.

### State the limits

The transformations are justified by the supplied source information. They should not be applied indiscriminately to unrelated data. Keep source records or suitable trace information where needed to review the decisions.

!!! warning "Common mistake — repeated-looking rows must be duplicates"
    Two different customers can book the same session, date and quantity. Similar values do not prove that records represent the same event. Removing legitimate rows would undercount attendance.

## Transformation must preserve meaning

### Explanation

Some values resemble numbers but function as identifiers. Converting them into a numeric type can remove information the task needs.

!!! example "Worked example — a participant identifier is not a quantity"
    A participant identifier is `"00127"`. Its five-character text representation is required by the receiving system.

    Converting it to integer `127` removes the leading zeros. That is not a harmless improvement, even though the digits appear numerically equivalent.

    In contrast, converting the booking quantity `"3"` to integer `3` may be appropriate because the quantity participates in arithmetic. Choose transformations from the field's meaning and requirement, not its appearance alone.

Dates also need source context. `03/04/2026` could mean 3 April or 4 March under different conventions. A common output format cannot resolve an unknown source meaning. Seek evidence or flag the value rather than guess.

## When is data wrangling used?

### Explanation

| Situation | Why preparation may be needed |
|---|---|
| Before analysis or reporting | Groupings, calculations and comparisons need meaningful, compatible values. |
| Combining sources | Field structures, codes, formats and units may differ. |
| Importing into a new application | The destination expects particular fields and representations. |
| Moving data between systems | Existing values need mapping without losing identities or relationships. |
| Processing repeated incoming files | Each delivery may need the same controlled preparation and checks. |
| Reusing data for a new purpose | The current structure may not support the new task directly. |

Wrangling can be a one-off preparation task or a repeated process. Repeated work can be automated where rules are understood and stable, but changed source formats or meanings still require review.

If data already meets the receiving task's requirements, unnecessary transformations add work and opportunities for error. Inspect the requirements and source before deciding what needs changing.

## Wrangling is not the same as analysis

### Explanation

**Wrangling** prepares data for a task. **Analysis** examines suitable data to answer questions, reveal patterns or support conclusions.

In the booking example, standardising dates and reconciling duplicate records prepare the data. Calculating attendance totals by date and interpreting changes in demand use the prepared data to answer a question.

The activities can be iterative: an unexpected total can reveal a preparation problem that needs investigation. That does not justify changing records simply to obtain a preferred conclusion.

## Keep uncertainty visible

!!! example "Worked example — a missing attendance count"
    One session has no recorded attendance value. Entering `0` would state that nobody attended, which is different from attendance being unknown.

    Investigate the source or retain an appropriate missing-value status. If the report excludes unknown values or uses an agreed estimate, explain that choice and its effect on the result.

    Wrangling should make the data usable while preserving uncertainty that matters. It must not manufacture evidence of an empty session.

Useful preparation records can identify the source, applied rules and unresolved issues. They help another developer explain why a value changed and determine whether the process remains appropriate after a source update.

## Recognise benefits and limitations

| Benefit | Limitation to explain |
|---|---|
| Makes records compatible for processing. | A mapping can be wrong if field meanings are misunderstood. |
| Reduces avoidable inconsistencies. | Consistency does not establish factual accuracy. |
| Supports more dependable totals and groupings. | Missing or incorrectly removed records can still distort results. |
| Makes repeated preparation more consistent. | Automated rules need checking and maintenance. |
| Reveals data-quality problems before use. | Revealing an issue does not automatically resolve it. |

[Data dimensions and maintenance](6-7-1-to-5-data-dimensions-and-maintenance-learn.md) explains the characteristics and quality issues that can influence this work. [Interrelationships](6-7-6-interrelationships-learn.md) develops judgements about transformation, assurance and available resources.

## Your turn

!!! question "Your turn — explain the need for wrangling"
    A college combines equipment-loan records from two departments. One file uses `item_number`, the other `equipment_id`. Quantities include text such as `"2"`. Equipment identifiers include `"00412"`. Loan dates follow different documented formats, and some return dates are missing because the items have not yet been returned.

    **A. Define:** explain data wrangling in your own words, referring to cleaning, transformation and organisation.

    **B. Apply:** propose four preparation actions and explain why each supports a combined report. Identify one value that should not simply be converted to a number.

    **C. Avoid a false conclusion:** explain why a missing return date should not automatically become today's date.

    **D. Recognise use:** give two situations, other than this loan report, where wrangling may be needed.

    **E. Evaluate a claim:** “Once every row has the same format, the data must be accurate and ready for any analysis.” Explain the limitations of this statement.

??? success "Check your answer — data wrangling"
    **A. Definition:** data wrangling cleans, transforms and organises source data so it is suitable for a defined analysis or further processing task.

    **B. Possible actions:** map the two identifier fields to an agreed field; convert suitable textual quantities into integers; interpret dates using their documented source formats; organise records into a common structure. Investigate actual inconsistencies or suspected duplicates using evidence rather than assuming every similar row is wrong. Keep `"00412"` as text where the identifier requires its leading zeros.

    **C. Missing return date:** the missing value represents an item not yet returned under this scenario. Substituting today's date would invent a return event and distort loan-duration or outstanding-loan reporting.

    **D. Other uses:** preparing survey data for analysis, importing customer records into a new application, combining sensor files or moving records between systems. Explain a concrete representation or quality issue for each chosen example.

    **E. Limitation:** shared formatting supports compatibility but does not prove factual correctness, completeness or suitability for every purpose. Meanings, missing records, duplication and unresolved uncertainty still matter. Readiness must be assessed against the intended task.

## Check your understanding

1. What are the three central activities in the definition of data wrangling?
2. Why can a correct calculation produce a misleading result from unprepared data?
3. Why should the intended use be established before preparation?
4. Why can converting a numeric-looking identifier lose information?
5. How does wrangling differ from analysis?
6. Why might a repeated wrangling process still need human review?

??? success "Check your answer — understanding questions"
    1. Cleaning, transforming and organising data so it is suitable for analysis or further processing.
    2. It can operate correctly on duplicated, misinterpreted or incomplete inputs, producing an answer that does not represent the real situation.
    3. It determines which fields, representations, distinctions and quality conditions must be preserved or established.
    4. Leading zeros or other meaningful formatting can be lost when text is treated as a quantity.
    5. Wrangling prepares data; analysis uses suitable data to investigate questions and draw conclusions.
    6. Sources, formats and meanings can change, while ambiguous or unexpected cases may require evidence-based investigation.

## Revision checklist

- I can define data wrangling using cleaning, transformation and organisation.
- I can explain its purpose in preparing data for analysis or further processing.
- I can identify situations where wrangling is needed.
- I can connect preparation actions to a particular task.
- I can distinguish suitable transformation from unintended loss of meaning.
- I can explain why suspected duplicates and missing values need careful interpretation.
- I can distinguish consistent formatting from proven factual accuracy.
- I can distinguish preparation from analysis and recognise the limits of automation.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

[Revisit Interrelationships](6-7-6-interrelationships-learn.md) · [Revision reference: Data systems, including wrangling steps](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.8.1, printed p. 33, PDF p. 42.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.8.1.

The specification establishes scope: the definition, purpose and uses of data wrangling. The depth guide clarifies cleaning, transforming and organising raw data for analysis or further processing. Scenarios, questions and prepared records are original teaching material, not official assessment questions. The detailed five-step treatment belongs to 6.8.2.
