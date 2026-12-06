---
title: 6.7.1–6.7.5 Data dimensions and maintenance
description: Understand the six Vs of Big Data, their effects on data handling, data quality assurance and the time, skills and cost of maintenance.
---

# 6.7.1–6.7.5 Data dimensions and maintenance

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-07-dimensions-maintenance/6-7-0-dimensions-maintenance.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    This page covers **6.7.1–6.7.5**. The broader evaluative requirement in **6.7.6** is a separate aspect; see the [interrelationships revision reference](../../ca106-data/6-07-dimensions-maintenance/6-7-6-interrelationships.md).

## What you will learn

| Reference | Focus |
|---|---|
| 6.7.1 | Define the six Vs and explain their effects on gathering, storing, maintaining and processing data. |
| 6.7.2 | Define Big Data and explain its multiple dimensions. |
| 6.7.3 | Explain how each dimension affects gathering and maintenance. |
| 6.7.4 | Define the named data quality assurance approaches and explain their purpose and use. |
| 6.7.5 | Explain how time, skills and cost affect maintenance. |

## Start with a problem

An activity-centre organisation combines booking records, equipment-sensor readings, customer messages and photographs. Readings arrive continuously, demand rises during holidays, and some devices supply incorrect timestamps.

Keeping this data useful involves more than providing a larger storage device. The organisation must handle different representations, changing patterns, rapid arrival and uncertain quality. It must also decide what information is useful and provide the time, skills and funding needed to maintain it.

This scenario illustrates the dimensions. A single small centre collecting these records is not automatically operating a Big Data system.

## 6.7.2 What is Big Data?

### Explanation

**Big Data** describes datasets whose scale, speed, diversity or other characteristics create challenges for conventional approaches to gathering, storage, maintenance and processing in their operating context. Suitable handling may require specialised or scalable approaches.

It has **multiple dimensions**. The amount of data matters, but “a very large spreadsheet” is an incomplete explanation. A rapidly changing stream from many sources can be difficult to manage even before considering its total size.

There is no single number of records in these curriculum requirements that makes every dataset Big Data. Explain the characteristics and resulting handling challenges rather than inventing a universal threshold.

## 6.7.1 The six Vs

### Explanation

| Dimension | Definition | Example |
|---|---|---|
| **Volume** | The amount of data collected or held. | Years of readings from thousands of sensors. |
| **Variety** | The different forms, formats and sources of data. | Tables, free-text messages, photographs and sensor events. |
| **Variability** | Changes in data characteristics, meaning, patterns or arrival rates over time. | Holiday peaks, altered message formats or a changed interpretation of a status code. |
| **Velocity** | The speed at which data arrives and needs to be handled. | Readings arriving every second and needing prompt updates. |
| **Veracity** | The trustworthiness and quality of data, including uncertainty and error. | Missing readings, inaccurate timestamps or unreliable reports. |
| **Value** | The usefulness or benefit obtainable from data for a defined purpose. | Using attendance evidence to improve staffing decisions. |

### Distinguish related dimensions

**Variety** concerns differences between kinds of data; **variability** concerns changes and fluctuations over time. Having photographs and tables illustrates variety. A source changing its field meanings illustrates variability.

**Velocity** concerns speed. **Variability** can concern fluctuations in that speed. A steady high-rate stream has high velocity; an unpredictable surge adds a variability challenge.

**Veracity** concerns whether evidence is trustworthy. **Value** concerns whether it helps achieve a purpose. Accurate data can still have little value for a particular decision.

!!! warning "Common mistake — replace variability with another V"
    Use the six dimensions named in this specification: **volume, variety, variability, velocity, veracity and value**. Other sources may present different lists, but those do not change the required curriculum list.

## 6.7.1 and 6.7.3 Effects on data handling

### Explanation

**Gathering** obtains data from sources. **Storage** retains it in a suitable representation. **Maintenance** keeps it usable through activities such as updates, corrections and checks. **Processing** transforms or analyses it to produce a result.

| Dimension | Gathering | Storage | Maintenance | Processing |
|---|---|---|---|---|
| Volume | Collection must handle the number and size of incoming records. | Capacity and expansion must accommodate growth. | Checking and correcting many records takes resources. | Large datasets may need work divided or processed in suitable batches. |
| Variety | Different sources require appropriate collection interfaces. | Different representations need suitable structures and descriptive information. | Rules must suit each format and source. | Data may need interpretation or conversion before combination. |
| Variability | Collection must accommodate changing rates and source formats. | Structures and recorded versions must support change. | Update mappings and rules when meanings or formats change. | Account for changing patterns rather than assuming historical conditions still apply. |
| Velocity | Collection must keep pace or manage delayed arrivals. | Saving must support the incoming rate. | Updates and checks may need rapid execution. | Results may need prompt processing within a response window. |
| Veracity | Record source information and identify suspect inputs. | Retain enough context to interpret uncertainty and corrections. | Investigate errors and correct them with evidence. | Avoid treating uncertain or missing values as established facts. |
| Value | Gather information relevant to a clear purpose. | Retain useful data with an appropriate retention approach. | Prioritise keeping important information usable. | Produce outputs that support an actual decision or service. |

!!! example "Worked example — gathering and maintaining sensor readings"
    A network supplies readings every second. Some arrive late, and holiday demand produces sharp peaks.

    - **Velocity:** collection and updating must support the rate; a process that falls behind produces stale information.
    - **Variability:** peak rates require capacity beyond the usual flow, and changed device formats require updated collection rules.
    - **Veracity:** an impossible timestamp should be investigated or flagged, rather than silently accepted as trustworthy.
    - **Volume:** retained readings accumulate, increasing storage and checking work.

    A backlog is not solved merely by deleting inconvenient readings. The handling decision must preserve the information required for the task.

!!! example "Worked example — value guides useful collection"
    Managers need to know how attendance varies by session to plan staffing. Relevant records include session identifiers, scheduled times and actual attendance.

    Collecting unrelated high-resolution photographs would add volume and variety without necessarily supporting that decision. More data does not automatically create more value. A useful collection needs a defined purpose and a way to turn evidence into an appropriate output.

## 6.7.4 Data quality assurance

### Explanation

**Data quality assurance** uses planned checks and controls to make data sufficiently trustworthy and fit for its intended use. The specification groups validation, verification, reliability, consistency, integrity and redundancy under this requirement.

Some labels describe qualities as well as approaches to assuring them. Explain what is being assured and which practical check or control provides evidence.

### Validation

**Validation** checks whether data satisfies specified rules, such as permitted types, ranges, formats or required fields. It is used during entry, import and later checking.

For example, a session quantity must be an integer from 1 to 6. A range check rejects `9`, but an accepted `3` could still be the wrong quantity for the customer's request.

**Purpose:** prevent or identify data that breaches defined rules. **Limit:** passing validation does not prove factual accuracy.

### Verification

**Verification** checks whether data matches its source or another authoritative reference. Methods include checking a transcription against the source and comparing independent entries.

If a member identifier is entered twice, a mismatch can reveal an entry mistake. Matching entries still do not guarantee accuracy if both repeat the same wrong value.

**Purpose:** detect copying or entry discrepancies. **When used:** transcription, transfer and checking important entered details against evidence.

!!! warning "Common mistake — validation and verification are interchangeable"
    A syntactically valid identifier can refer to the wrong person. Validation checks its permitted form; verification checks it against the appropriate source.

### Reliability

**Reliability** concerns how dependably a source or collection process produces trustworthy data under relevant conditions. Assess it using evidence, rather than assuming a reputable label guarantees every record.

Check a sensor against known reference readings and review whether it repeatedly produces dependable results. A source that consistently reports a biased value is repeatable but not thereby accurate.

**Purpose:** establish confidence in the source and process. **When used:** selecting sources, checking devices and reviewing recurring quality problems.

### Consistency

**Consistency** concerns whether representations and related values agree according to defined rules, across records, systems or time.

If one system uses `C` for confirmed and another uses it for cancelled, a shared letter does not mean a shared meaning. Define mappings and check that imported values retain the intended interpretation.

**Purpose:** avoid contradictions and incompatible representations. **When used:** combining datasets, synchronising systems or reviewing repeated information.

### Integrity

**Integrity** concerns preserving data's correctness, completeness and valid relationships as it is stored, changed or transferred.

A booking should refer to an existing session. Relationship checks can prevent a booking being assigned to a non-existent session; controlled updates can prevent changes leaving related records inconsistent.

**Purpose:** protect the data and its relationships from invalid or incomplete change. **When used:** storage, updates, deletion and transfer. A relationship check does not establish that the selected existing session is the one the customer intended.

### Redundancy

**Redundancy** means additional or duplicated data beyond a single representation. Its effect depends on why it exists and how it is controlled.

Unnecessary repeated customer details can produce conflicting versions and increase update work. Deliberate additional copies can support availability, recovery or comparison, but must be managed and checked.

**Purpose in assurance:** identify and control unwanted duplication, and maintain useful additional copies appropriately. **When used:** reviewing duplicated records, synchronised copies and recovery arrangements.

!!! example "Worked example — duplication or useful additional copy?"
    Two live customer records have the same identifier but different telephone numbers. This uncontrolled duplication makes the current contact detail uncertain. Investigate the source evidence before merging or deleting anything.

    A separate managed recovery copy serves a different purpose. Its usefulness depends on being complete enough, sufficiently current for the recovery requirement, and recoverable in practice. Copying incorrect data does not make it accurate.

## 6.7.5 Factors affecting maintenance

### Explanation

Maintenance needs **time, skills and cost** to be considered explicitly.

| Factor | Meaning and impact | Example |
|---|---|---|
| Time | Staff and processing time available for updates, checks and corrections. | A manual daily review may leave rapidly changing availability outdated. |
| Skills | Knowledge and practical ability needed to manage structures, sources and quality checks. | A developer must understand a changed source format before altering its import mapping. |
| Cost | Resources required for storage, tools, personnel and ongoing operation. | Retaining more history increases storage and administration costs. |

### Time

Checks take time, and delays can reduce usefulness. A correct contact list from last year may no longer be suitable for today's notifications. Plan how frequently values need reviewing and how faults are investigated.

Automation can repeat stable checks rapidly, but designing those checks and handling exceptions still require effort. “Automated” does not mean maintenance-free.

### Skills

Different data forms and systems require appropriate expertise. Incorrectly converting identifiers to numbers can remove leading zeros; misunderstanding status codes can reverse their meaning. Training, documentation and access to the right expertise support dependable maintenance.

### Cost

Consider initial and recurring expenditure. A tool may reduce manual effort but require setup, training, licences or computing capacity. A low purchase price does not establish a low overall operating cost.

!!! example "Worked example — a maintenance schedule"
    A centre reviews 600 records manually. At an illustrative average of 30 seconds per record, one complete review takes:

    ```text
    600 × 30 seconds = 18,000 seconds = 5 hours
    ```

    If only two staff-hours are allocated, that schedule does not provide enough time for a complete review at the assumed rate, even before corrections are made.

    The calculation identifies a resource gap. It does not justify skipping important records or prove that automation can solve every check. Appropriate skills and the cost of a workable process must also be considered.

## Your turn

!!! question "Your turn — dimensions, quality and maintenance"
    A transport organisation combines ticket records, vehicle positions, customer messages and maintenance photographs. Position data arrives every few seconds, event days cause sharp peaks, and one source changes the meaning of a status field.

    **A. Identify dimensions:** give a distinct example of each of the six Vs. For each, explain one effect on gathering or maintenance. State how storage or processing is affected in two of your examples.

    **B. Select assurance approaches:** explain a suitable check or control for each problem:

    1. A copied vehicle identifier may differ from the source document.
    2. A passenger count is below its permitted minimum.
    3. A location device repeatedly disagrees with known reference positions.
    4. Two systems interpret the same status differently.
    5. A maintenance record refers to a vehicle that does not exist.
    6. Duplicate live records contain conflicting contact details.

    **C. Maintenance resources:** explain one effect each of time, skills and cost on keeping these datasets usable.

    **D. Evaluate a claim:** “The records pass validation and have two copies, so the data must be accurate.” Explain why the evidence is insufficient.

??? success "Check your answer — dimensions and maintenance"
    **A. Possible examples:**

    | Dimension | Evidence and handling implication |
    |---|---|
    | Volume | Retained position records accumulate; storage and checking capacity must grow appropriately. |
    | Variety | Tickets, messages and photographs need different collection and processing arrangements. |
    | Variability | Event peaks and changed status meanings require flexible collection capacity and updated mappings. |
    | Velocity | Frequent position updates need prompt gathering and processing to avoid stale locations. |
    | Veracity | Device faults or uncertain reports require source checks, flags and evidence-based correction. |
    | Value | Relevant data can support service planning; maintenance should preserve information needed for that purpose. |

    **B. Suitable approaches:**

    1. Verification: compare the entered identifier with the authoritative source.
    2. Validation: apply the specified range rule.
    3. Reliability assurance: assess the device and collection process against reference evidence, investigating recurring discrepancies.
    4. Consistency: establish and apply a shared meaning or explicit mapping.
    5. Integrity: check that the related vehicle exists and preserve valid relationships during updates.
    6. Redundancy control: investigate conflicting duplicates and reconcile them using authoritative evidence rather than deleting arbitrarily.

    More than one approach can contribute to the same problem; explain the particular purpose of each.

    **C. Resources:** time is needed for timely updates and investigation; skills are needed to interpret formats and correct faults safely; funding covers staff, tools and storage. Specific examples should show the effect rather than merely name the factor.

    **D. Insufficient evidence:** validation establishes compliance with rules, not factual truth. Additional copies may repeat the same error or conflict. Verification, dependable sources and appropriate consistency and integrity checks provide different supporting evidence.

## Check your understanding

1. Why is Big Data not defined by volume alone?
2. How do variety and variability differ?
3. Why does high velocity affect maintenance as well as gathering?
4. What is the difference between validation and verification?
5. Why is redundancy not always either beneficial or harmful?
6. How can limited time, skills or funding affect data quality?

??? success "Check your answer — understanding questions"
    1. Speed, forms, change, trustworthiness and usefulness also influence the challenges of handling it.
    2. Variety concerns different kinds and representations; variability concerns changing characteristics, meanings or patterns over time.
    3. Collected data may become stale unless updates and quality checks keep pace with the required service.
    4. Validation checks defined rules; verification compares data with its source or an authoritative reference.
    5. Uncontrolled duplication can create conflicts and extra work, while managed additional copies can support recovery or availability. Purpose and control determine the effect.
    6. Checks and corrections may be delayed, performed incorrectly or unsupported by adequate tools and capacity, leaving information less dependable or current.

## Revision checklist

- I can name and define the exact six Vs in the specification.
- I can define Big Data as multidimensional without inventing a fixed size threshold.
- I can distinguish variety from variability and velocity from fluctuations in rate.
- I can explain effects on gathering, storage, maintenance and processing.
- I can define all six named quality assurance approaches and explain when they are used.
- I can distinguish rule compliance from factual accuracy.
- I can explain both unwanted duplication and controlled additional copies.
- I can explain how time, skills and cost affect maintenance.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-07-dimensions-maintenance/6-7-0-dimensions-maintenance.md)

[Next aspect: 6.7.6 interrelationships revision reference](../../ca106-data/6-07-dimensions-maintenance/6-7-6-interrelationships.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.7.1–6.7.5, printed p. 33, PDF p. 42.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.7.1–6.7.5.

The specification establishes scope and its six-V list. The depth guide clarifies handling implications, quality assurance and maintenance resources. Scenarios, questions and the illustrative workload calculation are original teaching material, not official assessment questions. This page does not provide the full evaluative treatment of 6.7.6.
