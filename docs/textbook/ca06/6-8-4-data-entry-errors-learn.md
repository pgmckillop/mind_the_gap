---
title: 6.8.4 Data entry errors
description: Recognise transcription and transposition errors, explain how and why they occur, and trace their effects on stored data and outputs.
---

# 6.8.4 Data entry errors

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

!!! info "Learn and practise"
    Compare each recorded value with its source before classifying the error. Complete **Your turn** before opening **Check your answer**.

    This page covers **6.8.4**: types of data entry errors and how and why they occur. The specified methods for avoiding errors are developed separately in **6.8.5**.

## What you will learn

You will:

- Define and recognise **transcription errors**.
- Define and recognise **transposition errors**.
- Explain how errors arise during entry or copying.
- Connect errors to plausible causes rather than assume every incorrect record has the same cause.
- Explain how a small entry error can affect retrieval, processing and decisions.

## Start with a problem

An equipment-loan form shows item code `EQ482`. A member of staff records `EQ428`. The recorded code has the correct length and pattern, but its final two digits are reversed.

The system may reject the code if it does not exist. More seriously, it might identify another real item. Looking plausible does not establish that the entered value matches the source.

## What is a data entry error?

### Explanation

A **data entry error** occurs when data is recorded incorrectly during entry or transfer into the working record. Compare what should have been recorded with what was actually recorded.

A source can itself contain inaccurate information. Copying that information faithfully does not introduce a new copying error, although the resulting data may still be factually wrong. Distinguish **incorrect source information** from **a mismatch introduced while recording it**.

| Situation | What can be concluded? |
|---|---|
| Source says `482`; entered value is `428`. | Recording changed the order of two digits. |
| Source says `482`; entered value is `483`. | A digit was recorded incorrectly. |
| Source and entry both say `482`, but the actual item is `483`. | The source information needs investigation; the entry matches the supplied source. |
| A value looks unusual but no source evidence is available. | Investigate before asserting the type or cause of an error. |

## Transcription errors

### Explanation

A **transcription error** occurs when information is recorded incorrectly while it is copied or entered. The recorded value differs from the intended source value.

This can involve substituting a character, omitting information, inserting an extra character or copying the wrong value into a field.

!!! example "Worked example — a changed digit"
    | Source | Entered value | What changed? |
    |---|---|---|
    | Participant code `P527` | `P537` | The digit `2` was recorded as `3`. |

    This is a transcription error. The code was copied incorrectly through a substitution; the problem is not a reversal of the original character order.

    A possible cause is pressing the wrong key. The mismatch alone does not prove the exact cause: the person might also have misread the source or copied from another row.

### Other forms of incorrect transcription

| Source | Entered value | Description |
|---|---|---|
| `Harrison` | `Harison` | A letter was omitted. |
| `AB527` | `ABB527` | An extra letter was inserted. |
| Quantity `6` | Quantity `9` | A value was substituted, perhaps through misreading. |
| One participant's contact detail | Another participant's contact field contains it | The value was placed against the wrong record or field. |

A value copied into the wrong record can be perfectly formatted and factually correct for someone else. Its relationship to the intended record is what is wrong.

## Transposition errors

### Explanation

A **transposition error** occurs when the order of characters or numbers is reversed during recording. A common example swaps two adjacent digits while retaining the digits themselves.

!!! example "Worked example — the same digits in the wrong order"
    | Source | Entered value | What changed? |
    |---|---|---|
    | Item code `EQ482` | `EQ428` | The final digits `8` and `2` exchanged positions. |
    | Surname `Smith` | `Smiht` | The final letters `t` and `h` exchanged positions. |
    | Quantity `24` | `42` | The two digits were reversed. |

    These are transposition errors. They change order rather than simply replace one character with a different one.

    A possible cause is entering remembered characters in the wrong sequence or pressing keys in the wrong order.

### How the labels relate

Transcription is a broad description of recording information incorrectly. A transposition can occur during that recording process. When comparing the two named types in a question, use **transposition** as the more specific description where a reversal is evident, and explain which characters changed order.

For an ordinary substitution or omission, explain it as a transcription error. Do not rely only on the label: identify the difference between source and entry.

!!! warning "Common mistake — any changed number is a transposition"
    `527` becoming `537` substitutes a digit. `527` becoming `572` reverses the order of `2` and `7`. The second has the defining order change.

## How and why errors occur

### Explanation

Errors can arise from the interaction between the source, the person entering it, the interface and working conditions.

| Contributing condition | How it can lead to an error | Example |
|---|---|---|
| Difficult source presentation | Characters or row boundaries are misread. | A handwritten `6` is read as `9`. |
| Similar characters | A person chooses the wrong symbol. | Letter `O` and digit `0` are confused in a code. |
| Repeated copying between views | The person loses their place or uses another row. | A telephone number is entered against the next participant. |
| Time pressure | Entry is rushed and checking is reduced. | Two digits are entered in the wrong order. |
| Distraction or interruption | The person resumes at the wrong position. | Part of a code is omitted or repeated. |
| Fatigue or repetitive work | Attention to individual values becomes harder to sustain. | A familiar-looking value is entered instead of the source value. |
| Unclear labels or layout | A value is placed in the wrong field. | A booking date is entered as the session date. |

These are plausible contributing factors, not evidence that a particular individual was careless. Investigate the circumstances before assigning a cause. A pattern of similar errors can indicate a source or interface problem that affects many users.

!!! example "Worked example — describe cause with appropriate certainty"
    A staff member repeatedly confuses `O` and `0` in printed equipment codes.

    “The entered code differs from the source by a substituted character” describes the observable error. “The print makes the symbols difficult to distinguish” is a possible explanation to investigate.

    Reviewing the source and observing the entry task can provide stronger evidence than assuming the cause from the final value alone.

## Why a small error matters

### Explanation

An incorrect entry can pass through later functions if they have no evidence that it differs from the source.

| Error | Possible consequence |
|---|---|
| A participant identifier is wrong. | Search finds no record or retrieves the wrong participant. |
| Quantity `24` becomes `42`. | Fees, stock allocations or attendance totals are inflated. |
| A session date is entered incorrectly. | A booking appears on the wrong attendance list. |
| Contact information is assigned to another person. | Notifications go to the wrong recipient. |
| An item code identifies another valid item. | The system changes the wrong equipment record. |

Consequences depend on the application and its checks. Do not claim that every transposition must cause the same outcome.

!!! example "Worked example — trace an incorrect quantity"
    A source request is for **24 items at £8 each**. The quantity is entered as `42`.

    ```text
    Intended calculation: 24 × £8 = £192
    Recorded calculation: 42 × £8 = £336
    Difference: £144
    ```

    The multiplication can be correct for the recorded quantity while the resulting bill is wrong for the actual request. This is an input error, not evidence that the multiplication operator malfunctioned.

    If the application permits quantities from 1 to 50, both `24` and `42` meet the range rule. A range-valid value can still differ from the source.

## Recognise the limits of checking

### Explanation

A validation rule can reject entries that break a defined pattern or range. It cannot establish that every acceptable value was copied faithfully.

Comparing an entry with its source can reveal a mismatch. However, the source itself may still need checking for factual accuracy. These are different questions.

!!! warning "Common mistake — no validation message means correct entry"
    A reversed identifier can have the right length and permitted characters. A substituted quantity can lie within the allowed range. The absence of a rule violation does not prove that the entry matches its source.

The methods specified for reducing these errors—validation, double-entry verification, drop-down menus and pre-filled boxes—belong to **6.8.5**. Here, the task is to recognise the errors and explain their occurrence.

## A method for classifying an example

1. Establish the intended source value and the recorded value.
2. Compare their characters, positions and association with the record.
3. Identify a substitution, omission, insertion or reversal where evident.
4. Name the most appropriate type and explain the difference.
5. Give a plausible cause, distinguishing it from a proven cause.
6. Trace a relevant possible consequence for the application.

For example: “Recording `P572` instead of `P527` is a transposition because the last two digits are reversed. It could result from entering the digits in the wrong sequence. If both codes exist, a lookup might retrieve the wrong participant.”

## Your turn

!!! question "Your turn — identify and explain errors"
    **A. Classify the changes**

    For each row, identify the most appropriate error type and explain exactly what changed.

    | Source | Entered value |
    |---|---|
    | `AB164` | `AB146` |
    | `Morgan` | `Morgn` |
    | `P803` | `P903` |
    | `Clark` | `Clrak` |
    | `EQ24` | `EQQ24` |

    **B. Explain occurrence**

    Choose two examples. Give a plausible contributing condition for each and explain why the final entry alone does not prove that cause.

    **C. Trace the consequence**

    A source quantity of `18` is entered as `81`. Each item costs £5, and the system permits quantities from 1 to 100. Calculate the intended and recorded totals. Explain why the range check may not detect the error.

    **D. Distinguish source and entry**

    A clerk copies an incorrect telephone number exactly from a supplied form. Explain why factual inaccuracy is established but a new transcription mismatch has not been demonstrated.

??? success "Check your answer — data entry errors"
    **A. Classifications:**

    | Change | Type and explanation |
    |---|---|
    | AB164 → AB146 | Transposition: `6` and `4` exchange order. |
    | Morgan → Morgn | Transcription: the letter `a` is omitted. |
    | P803 → P903 | Transcription: `8` is replaced by `9`. |
    | Clark → Clrak | Transposition: `a` and `r` exchange order. |
    | EQ24 → EQQ24 | Transcription: an additional `Q` is inserted. |

    **B. Possible causes:** a difficult source or lost place could contribute to an omission; rushed keying could contribute to a reversal or substitution. These are hypotheses. Source presentation, observation or an account of the entry task would be needed to support a particular explanation.

    **C. Consequence:** the intended total is `18 × £5 = £90`. The recorded total is `81 × £5 = £405`, an excess of **£315**. Both quantities satisfy the 1–100 rule, so that range check does not distinguish the incorrect copy from an acceptable request.

    **D. Source accuracy:** the entered value matches the source, so no copying difference is shown. The incorrect source value still needs investigation and correction using appropriate evidence. A source error and an entry mismatch should not be treated as the same observation.

## Check your understanding

1. What is a transcription error?
2. What is the defining feature of a transposition error?
3. Why should classification include an explanation of the changed value?
4. How can working conditions or presentation contribute to errors?
5. Can a correctly calculated output still be wrong for the intended task?
6. Why does a permitted format or range not prove a faithful entry?

??? success "Check your answer — understanding questions"
    1. Information is recorded incorrectly while being copied or entered, for example through a substitution or omission.
    2. The order of characters or numbers is reversed.
    3. It shows the evidence for the label and distinguishes different kinds of mismatch.
    4. Difficult sources, unclear labels, interruptions, fatigue or time pressure can cause misreading, lost position or incorrect keying.
    5. Yes. Correct processing of an incorrectly entered value can produce an unsuitable output for the actual request.
    6. Another incorrect value may satisfy the same rule. Rule compliance and agreement with the source are different properties.

## Revision checklist

- I can define transcription and transposition errors.
- I can recognise substitutions, omissions, insertions and reversals in examples.
- I can explain why transposition is the specific description for a changed order.
- I can distinguish plausible causes from proven causes.
- I can explain how source presentation, interface design and working conditions contribute.
- I can trace consequences for retrieval, calculations and decisions.
- I can distinguish incorrect source information from an entry mismatch.
- I can explain why validation alone does not establish a faithful copy.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

[Revisit Data system core functions](6-8-3-data-system-core-functions-learn.md) · [Related textbook page: Data wrangling steps](6-8-2-data-wrangling-steps-learn.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.8.4, printed p. 34, PDF p. 43.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.8.4.

The specification establishes the two named types and the requirement to understand how and why they occur. Scenarios, values and questions are original teaching material, not official assessment questions. Causes described as possible are illustrative explanations rather than established findings about a particular incident.
