---
title: 6.7.6 Interrelationships
description: Judge approaches to maintaining, transforming and quality assuring data by connecting its dimensions with quality requirements and available time, skills and cost.
---

# 6.7.6 Interrelationships

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-07-dimensions-maintenance/6-7-6-interrelationships.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Data dimensions and maintenance: 6.7.1–6.7.5](6-7-1-to-5-data-dimensions-and-maintenance-learn.md) for the six Vs, quality assurance approaches and maintenance factors used here.

## What you will learn

You will explain the interrelationships between:

- The dimensions of data: volume, variety, variability, velocity, veracity and value.
- Data quality assurance: validation, verification, reliability, consistency, integrity and redundancy.
- Maintenance factors: time, skills and cost.

You will use those relationships to judge the suitability of **maintaining, transforming and quality assuring data** in digital software development, addressing **6.7.6**.

A developed judgement connects the characteristics of a particular dataset to a proposed approach, considers constraints and alternatives, and identifies limitations.

## Start with a problem

A transport application receives vehicle positions every few seconds, combines them with timetables and shows expected arrivals. One source changes its timestamp format. Some readings arrive late, and staff have limited time to investigate errors.

Accepting every record quickly may produce unreliable arrival information. Manually verifying every reading may be too slow. Rejecting anything unfamiliar may remove useful evidence.

The developer needs an approach that reflects the data's characteristics, the consequences of poor quality and the resources available. These considerations cannot be judged independently.

## What is an interrelationship?

### Explanation

An **interrelationship** is a connection through which one factor affects another. In this topic, a data characteristic changes the quality controls needed; those controls require resources; resource limits influence how the work can be organised.

For example:

> High velocity makes prompt collection and updating important. Automated validation can check arriving records rapidly, but its rules need skilled preparation and maintenance. Unusual records still need investigation, so staffing and review time remain relevant.

This explains a chain of effects. Simply writing “velocity, validation and cost” names three factors without explaining their relationship.

| Connection | Consequence for a development decision |
|---|---|
| High volume and limited review time | Manual checking of every record may be impractical; repeatable checks can identify records needing attention. |
| Variety and consistency | Different formats and codes need understood mappings before combination. |
| Variability and skills | Changed source meanings require someone capable of updating rules and reviewing affected records. |
| Velocity and veracity | Rapid updates need quality checks that do not make uncertain data appear authoritative. |
| Value and maintenance cost | Resources should support a defined purpose rather than retaining and processing everything without justification. |
| Redundancy and integrity | Additional copies need controlled updates and recovery arrangements to avoid conflicting or incomplete versions. |

## Maintaining, transforming and quality assuring

### Explanation

| Activity | Purpose | Example |
|---|---|---|
| Maintaining | Keep data current and usable through updates, corrections and controlled retention. | Update a changed contact detail and preserve its relationship with the correct customer. |
| Transforming | Change representation, structure or units so data can be used appropriately. | Convert understood timestamps into a shared representation before comparison. |
| Quality assuring | Apply checks and controls to establish fitness for the intended use. | Validate ranges, verify disputed details and check relationships after an import. |

These activities overlap. A transformation can introduce faults, so its output needs checking. A quality check can reveal a record requiring maintenance. A maintenance update can create disagreement between copies if it is not propagated correctly.

!!! warning "Common mistake — transformation automatically improves quality"
    Converting data into a common format can make it easier to process while preserving or introducing errors. A consistently formatted wrong value is still wrong.

## Connect dimensions to assurance choices

### Explanation

| Data dimension | Possible assurance need | Resource implication and limitation |
|---|---|---|
| Volume | Automated rule checks and controlled investigation of flagged records | Tools reduce repetitive checking but need setup and do not establish factual accuracy for every accepted record. |
| Variety | Format validation, source verification and consistency mappings | Different inputs need appropriate expertise; one rule may not fit tables, images and free text. |
| Variability | Review rules when source formats, meanings or patterns change | Maintenance time and knowledgeable staff are needed; a previously correct mapping can become wrong. |
| Velocity | Fast initial checks, prompt updates and clear handling of delayed or uncertain records | Extensive synchronous checks may delay service, while insufficient checks can spread errors quickly. |
| Veracity | Source reliability checks, verification and explicit treatment of uncertainty | Investigation may be expensive; unresolved data should not silently become confirmed fact. |
| Value | Checks focused on the information and decisions that matter | Prioritisation needs a clear purpose and an understanding of the consequences of error. |

These are conditional choices, not fixed pairings. Validation may support several dimensions, while a single veracity problem may require verification, consistency and integrity checks together.

## Worked judgement 1: rapidly arriving vehicle positions

!!! example "Worked example — identify the conditions"
    A service receives positions from 2,000 vehicles every ten seconds while they are active. Users need current locations. Each record contains a vehicle identifier, timestamp and coordinates.

    Some devices send impossible coordinates, some valid-looking positions are inaccurate, and some updates arrive late.

### Explain the relationships

**Velocity** requires prompt collection and updating. **Volume** makes manual inspection of every event unrealistic. **Veracity** matters because a plausible but wrong position can mislead users.

Automated validation can check required fields, coordinate ranges and a recognised timestamp format. Integrity checks can confirm that the vehicle identifier exists. Timestamp checks can identify records that are too old for a current-location display under the service's stated freshness rule.

These controls do not prove that a plausible coordinate is the vehicle's real position. Reliability review of devices and investigation against appropriate reference evidence remain necessary.

### Judge a suitable approach

Use repeatable initial checks for arriving records and distinguish usable current data from records needing investigation. Maintain enough source and timing information to interpret late arrivals. A late event should not automatically overwrite a newer current position merely because it arrived later.

Rules need skilled development, testing and revision. Flagged records require allocated review time; otherwise an automated process can create a growing queue of unresolved issues.

### Compare and qualify

Manual verification of every event would add delay and staffing cost. Accepting every event would be quick but allow known quality problems into the displayed service. Automated checking with evidence-based investigation is a stronger fit under these conditions, provided its checks and review capacity meet the service's needs.

!!! note "Explain the limitation"
    Do not claim that a range check proves the location correct, or that automation removes staffing needs. The judgement should state what the controls can establish and what uncertainty remains.

## Worked judgement 2: combine sources without changing meaning

!!! example "Worked example — ambiguous dates and identifiers"
    Two booking systems must be combined. One supplies dates as `DD/MM/YYYY`; the other uses `MM/DD/YYYY`. Both contain a participant identifier such as `"00127"`. A file contains `03/04/2026`, but its source format is not recorded.

### Explain the relationships

**Variety** creates different representations. **Variability** becomes relevant if a source later changes its format. **Consistency** requires a common interpretation, while **verification** against source documentation or evidence is needed before an ambiguous value can be resolved.

Transforming `03/04/2026` by guessing a format could produce a valid-looking but incorrect date. Converting `"00127"` into a number could remove leading zeros that belong to the identifier.

### Judge a suitable approach

Establish and document each source's format and field meanings. Transform known dates into a common agreed representation while preserving the intended date. Retain identifiers as text where their specification requires leading zeros.

Check transformed records against representative source records, validate the output and check relationships such as bookings referring to existing sessions. Reconcile record counts and investigate unexpected losses, duplicates or mismatches.

For unresolved ambiguous dates, seek source evidence or hold the affected record for review instead of silently inventing a meaning. Keeping original values and source information can support investigation, but adds storage that needs managing.

### Compare and qualify

A single assumed conversion rule is cheaper to implement but unsuitable when formats differ. Source-specific mappings require more skills and maintenance but protect meaning. Even a correctly executed mapping cannot repair factual errors already present in the source without further evidence.

!!! warning "Common mistake — delete every repeated-looking record"
    Similar records may be legitimate separate events. Removing duplicates safely requires a defined rule and appropriate evidence; otherwise redundancy reduction can destroy useful data and damage integrity.

## Worked judgement 3: a small, important reference dataset

### Explanation

Not every suitable maintenance approach requires large-scale automation. A small dataset updated occasionally may justify careful manual verification, especially when the impact of an incorrect value is high.

Suppose a centre maintains a short list of session prices. Changes are infrequent, but a wrong price affects many bookings. A controlled update, comparison with the authorised price list, validation of the new value and checks on affected calculations can be proportionate.

The **volume** is small, but the **value** and consequences of error justify review effort. A large automated platform might cost more to develop and maintain than the task warrants. Conversely, relying on an informal unrecorded edit would provide weak assurance.

The judgement is based on workload and impact, not on a claim that manual work is always better for small data.

## Balance time, skills and cost explicitly

!!! example "Worked example — review capacity creates a maintenance limit"
    A daily import flags 120 records. Reviewing each takes an illustrative average of three minutes.

    ```text
    120 × 3 minutes = 360 minutes = 6 staff-hours
    ```

    Only two staff-hours are available. At the assumed rate, staff can review 40 records, leaving 80 unresolved that day if no other action is taken.

    Automation has identified a problem but has not supplied the resources to resolve it. Investigate recurring causes, improve collection or mapping where evidence justifies it, and allocate a workable review process.

    Do not weaken a justified rule merely to make the queue disappear. Changes to thresholds need evidence that the resulting quality remains suitable for the intended use.

A suitable proposal accounts for recurring work as well as initial setup. Tool costs, storage, training and investigation can continue after deployment. Staff need both the technical skill to change a mapping and the contextual knowledge to recognise when a change alters meaning.

## Make a developed judgement

Use the following sequence:

1. Identify the data's relevant dimensions and the intended use.
2. Explain the quality problem or maintenance need created by those characteristics.
3. Propose maintenance, transformation and assurance actions as appropriate.
4. Explain how time, skills and cost affect feasibility.
5. Compare a plausible alternative.
6. State limitations, assumptions and evidence needed to support the decision.

For example:

> “Source-specific date conversion is suitable because the inputs use different date conventions. Documented mappings and verification against the source reduce the risk of converting an ambiguous date incorrectly. This requires more preparation and expertise than applying one rule to every file, but the extra effort is justified where dates control session bookings. Unresolved dates should remain flagged for investigation; consistent formatting alone cannot establish the intended date.”

The statement connects factors and reaches a conditional conclusion. It does more than list the six Vs or say that quality checks are “important”.

## Your turn

!!! question "Your turn — judge a maintenance approach"
    A regional events service combines ticket sales, venue capacity records, customer messages and entry scans. Scans arrive rapidly when doors open. Two suppliers use different status codes, and one changes its file layout without warning. Staff have limited time for correcting records. Accurate attendance and remaining capacity are needed during events.

    **A. Relationships:** identify three relevant dimensions and explain how each creates a gathering, maintenance or assurance need.

    **B. Proposal:** recommend how the service should maintain current data, transform supplier records and quality assure the results. Include at least three named assurance approaches with specific purposes.

    **C. Resources:** explain how time, skills and cost affect your proposal, including work needed after initial setup.

    **D. Judgement:** compare your proposal with accepting every supplier record unchanged. Write an overall judgement with one limitation and one check needed before relying on the result.

    **E. Review capacity:** 90 records are flagged daily and each takes four minutes to review. Calculate the workload in staff-hours. Explain why knowing this matters if only three staff-hours are available.

??? success "Check your answer — interrelationships"
    **A. Possible relationships:**

    - Velocity: entry scans need prompt handling so attendance information remains current.
    - Variety: messages, ticket records and scans require different interpretations and collection arrangements.
    - Variability: changed layouts require mappings and validation rules to be reviewed.
    - Veracity: inaccurate or conflicting records need source evidence and investigation rather than automatic acceptance.

    Develop three relationships by connecting the characteristic to a specific handling consequence.

    **B. A suitable proposal:** use documented source-specific status mappings and detect unexpected layouts rather than silently interpreting them with an old rule. Update current records using the intended event and timing rules. Validate required fields and permitted values; verify uncertain mappings against supplier evidence; check consistency of status meanings and integrity of ticket-to-event relationships. Investigate suspected duplicates before removing them.

    **C. Resources:** automated checks can handle repeated work promptly, but need setup and maintenance skills. Review time is still needed for exceptions and supplier changes. Costs include staff, training, storage and tools as well as implementation.

    **D. Judgement:** controlled mapping and assurance are more suitable than unchanged acceptance because the sources differ and can change. Unchanged acceptance is initially simpler but can turn one supplier's code into an incorrect attendance status. The proposal still cannot prove that every plausible scan reflects a genuine entry; check representative transformed records and event totals against appropriate source evidence before relying on it.

    **E. Workload:** `90 × 4 = 360` minutes, or **six staff-hours**. Three hours allow 45 reviews at that assumed rate, leaving 45 unresolved. The proposal needs a workable response to the capacity gap; merely detecting faults is not sufficient maintenance.

## Check your understanding

1. What turns a list of factors into an explanation of an interrelationship?
2. Why can high velocity make both automation and exception review important?
3. Why must transformation preserve meaning as well as change format?
4. Why does small volume not imply low assurance needs?
5. Why should a judgement consider continuing maintenance costs?
6. Why can no single quality check establish complete fitness for use?

??? success "Check your answer — understanding questions"
    1. Explaining how one factor affects another and what that connection means for the proposed action.
    2. Automation can keep pace with repeated checks, but uncertain or unexpected cases still require investigation and resolution.
    3. A correctly formatted output can represent the wrong date, identifier or status if the original meaning was misunderstood.
    4. A small but important reference dataset can influence many decisions or transactions, making errors consequential.
    5. Sources, rules and records change; tools, staff, storage and investigation remain necessary after initial development.
    6. Validation, verification and other approaches answer different questions. Passing one check leaves other possible problems unresolved.

## Revision checklist

- I can connect data dimensions to specific maintenance and assurance needs.
- I can distinguish maintaining, transforming and quality assuring data.
- I can explain how transformation can introduce errors as well as improve usability.
- I can select assurance approaches for a stated problem and explain their limits.
- I can account for time, skills and cost, including exception-review capacity.
- I can compare a proposed approach with a plausible alternative.
- I can judge suitability using the intended use and consequences of poor quality.
- I can state assumptions and evidence gaps without inventing certainty.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-07-dimensions-maintenance/6-7-6-interrelationships.md)

[Revisit Data dimensions and maintenance: 6.7.1–6.7.5](6-7-1-to-5-data-dimensions-and-maintenance-learn.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.7.6, printed p. 33, PDF p. 42.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.7.6.

The specification establishes the relationships and evaluative scope. Scenarios, workload figures, questions and model judgements are original teaching material, not official assessment questions. Workload figures are illustrative assumptions, not measured organisational results.
