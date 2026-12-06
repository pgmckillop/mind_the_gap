---
title: 6.8.7 Data entry factors and data quality
description: Judge methods for reducing entry errors by connecting screen design, expertise and entry time to data quality.
---

# 6.8.7 Data entry factors and data quality

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-7-entry-factors.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Methods to avoid data entry errors](6-8-5-methods-to-avoid-data-entry-errors-learn.md) and [Factors impacting data entry](6-8-6-factors-impacting-data-entry-learn.md). Here, connect them and make supported judgements about quality.

## What you will learn

You will explain how factors impacting data entry affect data quality, and judge the suitability of methods to reduce errors, addressing **6.8.7**.

You will consider:

- Time available to create and test screens.
- Expertise needed to make them work appropriately.
- Time needed to enter, review and correct data.
- Validation, double-entry verification, drop-down menus and pre-filled boxes.
- Evidence, limitations and consequences when recommending a method.

The broader implementation judgement in **6.8.8** is a separate aspect. This page focuses on the relationship with data quality and choosing error-reduction methods.

## Start with a problem

An equipment-loan screen is quick to submit, but staff frequently select the wrong item and record incorrect contact details. A proposed replacement asks users to type every value twice.

The replacement might detect some mismatches, but it also adds entry time and does not solve every wrong-selection problem. A suitable improvement needs to address the actual error, work with the task and preserve the information the organisation needs.

## Explain the relationship, not just the factors

### Explanation

**Data quality** concerns whether data is sufficiently accurate, complete, consistent, current and otherwise fit for its intended use. Different entry decisions affect different aspects of quality.

| Entry factor | How it can affect quality | Example |
|---|---|---|
| Time to create screens | Rushed planning or testing can leave incorrect rules and confusing controls. | A valid minimum quantity is rejected because the boundary was implemented incorrectly. |
| Expertise to create screens | Misunderstood data relationships can record a valid value against the wrong entity. | A displayed equipment name is linked to another item's code. |
| Time to enter data | Pressure, repetition and difficult workflows can encourage omissions or rushed checking. | A user accepts a stale default without reviewing it. |
| Screen design and complexity | Labels, layout and control behaviour influence how accurately users interpret and complete the task. | Similar session labels lead to a permitted but unintended choice. |

More creation time does not automatically produce higher quality. Time must be used effectively, with appropriate expertise and evidence from testing and use. Likewise, a slower entry process is not automatically safer.

!!! example "Worked example — describe a chain of effects"
    “Insufficient time to test borrower selection can leave the previous borrower's telephone number on screen. Staff may accept the pre-filled value without noticing, so a valid-looking number is saved against the wrong person.”

    This connects development time, a control's behaviour and an actual quality problem. “Time affects accuracy” names a relationship without explaining its mechanism.

## Begin with the error and its consequence

### Explanation

Before choosing a method, establish what is going wrong, how often it occurs and why it matters.

| Evidence | Question it helps answer |
|---|---|
| Comparison with source records | Which entries differ from the intended values? |
| Validation failure records | Which rules are being breached or misunderstood? |
| Observation of users | Where do users hesitate, choose incorrectly or bypass review? |
| Saved records and submitted values | Does the fault arise during entry or later mapping and storage? |
| Task and correction timings | Is apparent entry speed creating work afterwards? |

Do not assume that a wrong record always proves a typing mistake. A faulty field mapping, outdated reference list or source error may be responsible. Choose a response to the cause rather than simply adding more controls.

## Judge validation against the rule it checks

### Explanation

Validation is suitable when acceptable input can be expressed through rules, such as a required value, permitted range or recognised code.

!!! example "Worked example — quantity errors"
    A loan permits integer quantities from 1 to 5. Records show quantities of `0` and `12`.

    **Recommendation:** validate type and inclusive range before accepting the record, with a clear correction message.

    **Quality benefit:** prevents values known to breach the loan rule from entering the accepted record.

    **Resource relationship:** implementation needs the correct rule, suitable programming skill and testing at and around the limits. Users need time and guidance to correct rejected entries.

    **Limitation:** if the intended quantity is `2` but the user enters `3`, the range rule does not identify the mismatch. Do not claim that validation establishes factual accuracy.

Overly restrictive or outdated rules can reject legitimate data and encourage inappropriate workarounds. The rule must match the task and be maintained as requirements change.

## Judge double entry against the copying risk

### Explanation

Double-entry verification compares repeated entries. It can be suitable for important details prone to accidental copying errors, where the additional effort is justified.

!!! example "Worked example — a new email address"
    Customers type a new email address to receive booking confirmations. Incorrect addresses repeatedly prevent confirmations reaching them.

    **Recommendation:** consider double entry alongside appropriate format validation and clear review of the address.

    **Quality benefit:** independent re-entry can reveal substitutions or transpositions that occur in only one entry. Format validation answers a different question.

    **Resource relationship:** entry takes longer, and the developer must implement comparison and mismatch handling correctly. Observe whether users actually re-enter the value or simply copy the first mistake.

    **Limitation:** identical incorrect entries match. The comparison does not prove that the address belongs to the customer or can receive mail.

Applying double entry to every field may add substantial work without proportional benefit. A quantity with a small permitted range and a session selected from existing records may need different protection from a long new contact address.

## Judge drop-downs against the choice set

### Explanation

A drop-down is suitable when users must choose from known alternatives and unrestricted typing would create inconsistent labels or unsupported values.

!!! example "Worked example — standardise equipment categories"
    Staff have entered “Camera”, “Cameras” and “Cam” for the same category. Reporting treats these as separate groups.

    **Recommendation:** use a current, clearly labelled category list, storing the associated approved code.

    **Quality benefit:** reduces free-text variation and supports consistent grouping.

    **Resource relationship:** someone must define and maintain the categories, implement label-to-code mapping and test saved values. Users must be able to find the right choice efficiently.

    **Limitation:** choosing an allowed but incorrect category remains possible. A long list, similar labels or an automatically selected first option can encourage wrong selections.

If the list omits a legitimate option, forcing users to pick the nearest available category creates inaccurate records. Provide a justified way to handle unavailable choices rather than treat every unlisted case as user error.

## Judge pre-filling against the source and context

### Explanation

Pre-filling is suitable when a dependable existing value or justified default can reduce unnecessary re-entry. It can remove opportunities for copying errors, but it also creates a risk of accepting unsuitable information.

!!! example "Worked example — an existing borrower's contact detail"
    Staff repeatedly copy a borrower's stored contact number into each new loan record.

    **Recommendation:** retrieve the selected borrower's current detail for review instead of requiring manual copying each time.

    **Quality benefit:** reduces transcription and transposition during re-entry.

    **Resource relationship:** the screen needs correct retrieval, refresh behaviour and rules for permitted edits. Existing details need an appropriate update process, and users need a clear opportunity to review them.

    **Limitation:** a stale number can be copied accurately from storage while remaining wrong in reality. A previous person's detail must not persist when selection changes.

A default is not a confirmed fact. Today's date may fit a booking-creation field but be unsuitable as a session date. Choose the default from the field's meaning, not merely from what is convenient to supply.

## Compare methods for the same task

| Task and risk | Suitable candidate | Why an alternative alone is weaker |
|---|---|---|
| Quantity breaches a known range | Validation | Double entry may reproduce the same out-of-range quantity twice. |
| Important new contact detail is mistyped | Double entry with appropriate validation | A format rule alone accepts many incorrect addresses. |
| Staff invent spelling variants for an approved category | Drop-down with maintained codes | A presence check accepts each inconsistent spelling. |
| Known details are repeatedly copied incorrectly | Pre-fill for review | Requiring another manual copy preserves the original copying opportunity. |

These are conditional comparisons. The most suitable solution may combine methods because a format rule, a matching check and an informed human review provide different evidence.

!!! warning "Common mistake — more controls must mean better quality"
    Redundant steps can create frustration and encourage users to bypass careful checking. Explain the specific risk each control addresses and check whether it works in the actual workflow.

## Include correction work when comparing entry time

!!! example "Worked example — faster submission is not the whole task"
    Two designs are trialled on comparable batches of 200 records. The following are **illustrative supplied observations**, not measured results from an actual system.

    | Measure | Design A | Design B |
    |---|---|---|
    | Entry time per record | 20 seconds | 25 seconds |
    | Records needing correction | 20 | 4 |
    | Correction time per affected record | 90 seconds | 90 seconds |

    ```text
    A: (200 × 20) + (20 × 90) = 5,800 seconds
    B: (200 × 25) + (4 × 90) = 5,360 seconds
    Difference: 440 seconds = 7 minutes 20 seconds
    ```

    A is quicker at initial entry, but B uses less combined entry-and-correction time under these assumptions and has fewer recorded errors.

    The evidence supports B for this defined comparison, not a universal conclusion. Check that the errors were identified using comparable, trustworthy review and consider whether the remaining errors have different consequences. Development, training and later maintenance time are excluded here.

Quality is not adequately described by error count alone. One incorrect identifier affecting a consequential record may matter more than several minor formatting inconsistencies. Examine the type and impact of the errors.

## Build a supported recommendation

Use this structure:

1. Identify the field, task and observed or plausible error.
2. Explain how screen creation, expertise or entry time contributes.
3. Recommend a method and describe what it prevents or detects.
4. Compare a plausible alternative or combination.
5. State a limitation and the evidence needed to check suitability.

!!! example "Worked example — a developed judgement"
    “A category drop-down is suitable because staff currently enter different labels for the same equipment category, reducing consistency in reports. Clear options linked to approved codes remove that free-text variation. The team needs time and expertise to test the mapping and maintain the list; a presence check alone would not standardise the labels. Users can still select the wrong category, so representative task observation and comparison of saved codes with the intended choices are needed before concluding that the form has improved accuracy.”

The judgement names evidence and explains its effect. It avoids unsupported statements such as “drop-downs eliminate mistakes” or “extra entry time is always worthwhile”.

## Your turn

!!! question "Your turn — choose methods for quality"
    A leisure centre's form records a new customer's email, a session selection, quantity and an existing member's contact number.

    Staff report three problems: inconsistent session labels, quantities above capacity and outdated pre-filled numbers. A developer proposes double entry for every field.

    **A. Relationships:** explain how creation time, expertise and entry time could each contribute to one quality problem.

    **B. Recommendation:** propose a suitable method or combination for each field. Explain a benefit and limitation, including how an outdated contact number should be addressed.

    **C. Alternative:** evaluate the proposal to require double entry for every field. Refer to the errors it would and would not detect.

    **D. Evidence:** identify three checks or observations that would help establish whether the revised form improves quality.

    **E. Compare total work:** for 100 records, design X takes 30 seconds per entry and requires ten corrections. Design Y takes 35 seconds and requires two corrections. Each correction takes 60 seconds. Calculate combined times and explain the result's limits.

??? success "Check your answer — quality judgements"
    **A. Possible relationships:** rushed testing can leave an unsuitable default or incorrect quantity rule; missing integration expertise can associate contact details with the wrong member; time pressure during entry can reduce review of pre-filled values. Explain the mechanism rather than merely listing the factor.

    **B. Suitable candidates:** use appropriate format validation and, where justified, double entry for a new email. Use a maintained, clearly labelled session list with correct codes. Validate quantity against the permitted rule and current relevant capacity. Pre-fill known contact details for review, with a controlled way to update outdated information. Each method addresses a different risk and still allows some inaccurate but permitted input.

    **C. Double entry everywhere:** it may reveal mismatches, but identical invalid quantities still match, repeated wrong selections remain wrong, and copying a stale number twice does not make it current. Added effort may be unjustified where a choice list or correct source retrieval addresses the problem more directly.

    **D. Evidence:** test quantity boundaries and current-capacity behaviour; compare displayed session labels with submitted and saved codes; check that member changes refresh related details; observe whether representative users review defaults and correct errors successfully. Compare records with appropriate source evidence to assess accuracy.

    **E. Calculation:**

    ```text
    X: (100 × 30) + (10 × 60) = 3,600 seconds = 60 minutes
    Y: (100 × 35) + (2 × 60) = 3,620 seconds = 60 minutes 20 seconds
    ```

    Y has fewer supplied errors but takes 20 seconds more combined time in this example. This is a trade-off, not proof that Y is unsuitable. Consider error severity and required quality as well as time. The figures exclude development and other costs and depend on comparable review and workload assumptions.

## Check your understanding

1. Why is a relationship explanation stronger than naming factors?
2. Why can a valid value still be inaccurate?
3. When is a drop-down more directly useful than double entry?
4. Why can pre-filling both reduce and propagate errors?
5. Why include correction work in a timing comparison?
6. What should an overall suitability judgement contain?

??? success "Check your answer — understanding questions"
    1. It shows how a factor changes entry behaviour and the resulting quality, supporting a reasoned action.
    2. It can satisfy a rule while differing from the intended fact or transaction.
    3. When the task requires a known standard choice and the main problem is inconsistent free-text entry.
    4. It avoids new copying mistakes but can reuse stale information or display a previous record's value if implemented incorrectly.
    5. Faster initial submission may create later work, so it can misrepresent the effort needed for usable records.
    6. The task and risk, relevant factors, a justified method, comparison, limitations and evidence needed to support the conclusion.

## Revision checklist

- I can explain how entry factors affect specific aspects of data quality.
- I can connect time and expertise to the behaviour of entry controls.
- I can judge all four specified error-reduction methods against a task.
- I can distinguish rule compliance, matching entries and factual accuracy.
- I can explain the risks of poor option lists and unsuitable pre-filled values.
- I can compare initial entry with combined entry-and-correction effort.
- I can consider error consequences rather than count alone.
- I can write a balanced recommendation with evidence and limitations.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-7-entry-factors.md)

[Revisit Entry methods](6-8-5-methods-to-avoid-data-entry-errors-learn.md) · [Revisit Entry factors](6-8-6-factors-impacting-data-entry-learn.md) · [Revision reference: implementation judgements](../../ca106-data/6-08-data-systems/6-8-8-implement-factors.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.8.7, printed p. 34, PDF p. 43.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.8.7.

The specification establishes the relationship and evaluative scope; the depth guide clarifies screen design, expertise, input time and error-reduction methods. Scenarios, questions and numerical comparisons are original teaching material, not official assessment questions. Timings and error counts are illustrative supplied figures, not actual trial results.
