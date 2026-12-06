---
title: 2.12.4 Test data and test plan
description: Select and create valid, invalid, boundary and erroneous test data, and prepare a test plan that records purposes, inputs, expected results and actual evidence.
---

# 2.12.4 Test data and test plan

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-4-test-data-plan.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Testing methods](2-12-2-testing-methods-learn.md) for boundary testing and [Automation](2-12-3-automation-learn.md) for repeating checks with supplied inputs and expectations.

## What you will learn

This page covers **2.12.4 Test data and test plan**:

- **2.12.4.1:** definitions, purposes and uses of valid, invalid, boundary and erroneous test data.
- **2.12.4.2:** creating appropriate test data.
- **2.12.4.3:** the steps and structure of a test plan, and when it is used.

You will connect inputs to requirements, state precise expected results and distinguish a planned check from evidence obtained by running it.

## Start with a problem

A booking form accepts integer ages from 16 through 65 inclusive. A developer enters `30`, sees it accepted and concludes that age validation works.

That result supports one ordinary accepted case. It does not show whether `16` and `65` are accepted, whether out-of-range values are rejected, or whether text causes an unhandled error.

A useful collection of test data deliberately explores different conditions. A test plan explains why those inputs were selected and records what happened when they were used.

## What is test data?

### Explanation

**Test data** consists of deliberately selected inputs used to investigate behaviour against requirements. It may include individual values, combinations of fields, complete records or prepared collections of records.

Good test data has a reason for being included. A value such as `16` becomes useful because a requirement identifies it as a permitted minimum, rather than because it is a convenient number.

Test data supports two related questions:

- **Correctness:** does the solution produce the required result for acceptable inputs?
- **Robustness:** does it handle unacceptable or inappropriate inputs in the specified way without uncontrolled failure?

No small collection proves that every possible fault is absent. Select a range of meaningful cases and explain what each establishes.

## Four types of test data

### Explanation

| Type      | Meaning                                                                                            | Purpose and appropriate use                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Valid     | Meets the stated input rules.                                                                      | Check that acceptable inputs produce the required behaviour. Include ordinary permitted values as well as permitted limits. |
| Invalid   | Violates one or more stated input rules.                                                           | Check that unacceptable input is rejected or otherwise handled as specified.                                                |
| Boundary  | Lies at or close to a limit or transition.                                                         | Check behaviour where a small change in input can change the expected outcome.                                              |
| Erroneous | Wrong or inappropriate for the expected input, such as text supplied where an integer is required. | Check handling of inappropriate input and relevant error conditions.                                                        |

These descriptions can overlap. Boundary data may be valid or invalid. Erroneous input is also invalid when it violates the stated rules. The specification lists the four types without requiring them to be mutually exclusive.

On this page, **invalid** includes any input that violates the rule, while **erroneous** highlights an inappropriate kind of input. State the rule and explain the selection rather than relying on the category label alone.

!!! warning "Common mistake — a boundary value must be invalid"
For an inclusive range of 16–65, `16` and `65` are valid boundary values. `15` and `66` are invalid values immediately outside the boundaries.

## Valid test data

### Explanation

Valid inputs satisfy the rules for the field or operation. They help establish that the solution accepts permitted input and processes it correctly.

For the age range, `30` is an ordinary valid integer. It is useful for checking the normal accepted path, but it does not test either limit.

!!! example "Worked example — a valid booking quantity"
A requirement allows integer quantities from one through six, at £8 per place. Quantity `3` is valid, and its expected fee is £24.

    The check should establish both acceptance and the correct calculation. Merely observing that no error message appears would leave the calculation unchecked.

    The number `3` is valid because it meets the stated rule. The same number could be invalid for a different field with a different rule.

## Invalid test data

### Explanation

Invalid data breaches a stated requirement. For an age field restricted to integers from 16 to 65, integer `10` is invalid because it is below the minimum.

The expected outcome must say what rejection means. Depending on the requirement, the application might display a message, return a failure result or refuse to save the record. Do not invent additional behaviour that has not been specified.

!!! example "Worked example — reject without creating a record"
Suppose a booking requirement states that an out-of-range age must produce a validation message and must not create a booking.

    Submit age `10`, with all other fields valid. Check the message **and** confirm that no booking was created. Seeing a message alone would not establish the second part of the requirement.

## Boundary test data

### Explanation

Boundary inputs focus on limits and nearby values. For an integer range, a useful set includes the limit itself and the integer immediately on either side. This can reveal incorrect comparison operators and off-by-one errors.

!!! example "Worked example — both ends of an age range"
Requirement: accept integer ages **16 through 65 inclusive**.

    | Input | Classification | Expected range decision |
    |---|---|---|
    | 15 | Invalid boundary: just below minimum | Reject |
    | 16 | Valid boundary: minimum | Accept |
    | 17 | Valid boundary: just above minimum | Accept |
    | 64 | Valid boundary: just below maximum | Accept |
    | 65 | Valid boundary: maximum | Accept |
    | 66 | Invalid boundary: just above maximum | Reject |

    These selections target both transitions. If `16` is rejected, investigate the implementation against the inclusive rule; an incorrect comparison is one possible cause.

For lengths, counts and other limits, choose values appropriate to the requirement and input type. “One below” means something different for an integer count than for a measurement that permits decimal increments.

## Erroneous test data

### Explanation

Erroneous input is inappropriate for the expected field or operation. Supplying the text `"sixteen"` to a function expecting an integer is a useful example.

The test must specify the input representation. A numeric-looking string such as `"16"` is text, but a form may intentionally accept text and convert it. Whether that input is permitted depends on the interface requirement.

!!! example "Worked example — inappropriate input type"
A function accepts integer arguments only. Other types must return `False` without raising an unhandled exception.

    Supply the string `"sixteen"`. The expected result is `False`, with execution continuing normally. Record an exception if one occurs; do not record only that the input was rejected.

    This check investigates type handling. It does not replace testing the allowed integer range.

!!! warning "Common mistake — a plausible value proves factual accuracy"
A valid age can still be the wrong age for a person. These checks establish compliance with input rules, not the truth of every entered fact.

## Create data from the requirement

Use the following process:

1. Identify the field or operation and its exact rules.
2. Select an ordinary valid case to check normal behaviour.
3. Select values at and around relevant limits.
4. Add invalid and erroneous cases linked to specified restrictions.
5. State the expected outcome for each input before execution.
6. Check whether combinations of fields or existing records affect the result.

When checking one rule, keep other inputs acceptable where possible. Submitting an invalid age and a missing session together can obscure which condition caused rejection. Tests involving multiple invalid inputs may also be useful, but their purpose and expected behaviour need to be explicit.

## What is a test plan?

### Explanation

A **test plan** is a systematic record of the checks to be carried out and their outcomes. It connects the required behaviour to a procedure, selected data and evidence.

The specification identifies five elements:

| Required element                 | What to record                                          | Why it matters                                       |
| -------------------------------- | ------------------------------------------------------- | ---------------------------------------------------- |
| Identify tests to be carried out | The particular behaviour and check, expressed clearly.  | Makes the intended coverage visible.                 |
| Describe each test's purpose     | Why the check is needed.                                | Explains the requirement or risk being investigated. |
| Identify test data               | Exact inputs and relevant starting conditions.          | Allows someone to reproduce the check.               |
| Describe expected results        | The observable outcome required before the test is run. | Provides the basis for judging the result.           |
| Record actual results            | What was observed during execution.                     | Supplies evidence rather than a prediction.          |

Test identifiers, requirement references, status, evidence locations and retest notes are useful supporting fields. They do not replace these five elements.

### When to use it

Prepare the planned checks before execution, use the record while running them, and retain it for investigation and later retesting. Update it when requirements or implementation change, while preserving useful earlier evidence.

A plan supports individual component checks and larger workflows. It also makes omissions easier to notice: a plan containing only accepted values leaves rejection behaviour unexplored.

## A worked test plan

!!! example "Worked example — plan before execution"
The following requirement is specific to this example:

    **A function must return `True` for integer ages 16–65 inclusive. It must return `False` for other values, including non-integer types, without an unhandled exception.**

    These rows are planned checks. They have not been executed merely because the expected outcomes are known.

    | ID and test | Purpose | Test data | Expected result | Actual result |
    |---|---|---|---|---|
    | A1 Ordinary accepted age | Check the normal accepted path | Integer `30` | Return `True`; no unhandled exception | Not executed |
    | A2 Below minimum | Check lower rejection | Integer `15` | Return `False`; no unhandled exception | Not executed |
    | A3 At minimum | Check inclusive lower limit | Integer `16` | Return `True`; no unhandled exception | Not executed |
    | A4 Above minimum | Check just inside lower limit | Integer `17` | Return `True`; no unhandled exception | Not executed |
    | A5 Below maximum | Check just inside upper limit | Integer `64` | Return `True`; no unhandled exception | Not executed |
    | A6 At maximum | Check inclusive upper limit | Integer `65` | Return `True`; no unhandled exception | Not executed |
    | A7 Above maximum | Check upper rejection | Integer `66` | Return `False`; no unhandled exception | Not executed |
    | A8 Text input | Check inappropriate type | String `"sixteen"` | Return `False`; no unhandled exception | Not executed |

    Run each check using the identified input and observe both the return value and whether execution raises an exception. A8 is one erroneous case, not exhaustive coverage of every non-integer type.

## Record and interpret actual results

### Explanation

An expected result comes from the requirement. An actual result comes from execution. Keep them separate, even when they are identical.

!!! example "Worked example — an illustrative failure and retest"
Suppose A3 is executed and the function returns `False` without an exception. The following is a **hypothetical record**, illustrating how to document that observation:

    | Test/run | Expected result | Actual observation | Status and next action |
    |---|---|---|---|
    | A3, original version | `True`; no unhandled exception | Returned `False`; no exception | Fail: investigate rejection at the inclusive minimum. |
    | A3, corrected version | `True`; no unhandled exception | Returned `True`; no exception | Pass on retest; repeat other relevant checks. |

    Record the correction, tested version and evidence as appropriate. Preserve the original failure rather than overwriting it with a pass. This example is not a claim of execution against your application.

A rejected invalid input can be a pass. If A2 returns `False` without an exception, it matches the requirement. Conversely, accepted invalid input is a failure even though the application appears to complete normally.

!!! warning "Common mistake — copy expected results into actual results"
Leave unexecuted tests marked **Not executed**. Do not mark them passed or fabricate evidence. If execution is blocked, record the obstacle so that the gap remains visible.

## Your turn

!!! question "Your turn — create data and a test plan"
An equipment-loan function accepts a quantity. Its requirement is:

    **Return `True` for integer quantities from 1 through 6 inclusive. Return `False` for all other values, including other types, without an unhandled exception.**

    **A. Create data**

    Select an ordinary valid input, values at and immediately around both limits, and one erroneous input. For each, explain its classification and expected result. Avoid duplicate rows when one value serves more than one purpose.

    **B. Prepare a plan**

    Use columns for test identification, purpose, exact test data, expected result and actual result. Keep actual results as **Not executed** until you run the checks.

    **C. Execute and record**

    Use the following deliberately faulty function. Run it with your selected inputs and complete the actual-results column, including any exception. Decide pass/fail by comparison with the requirement.

    ```python
    def quantity_allowed(quantity):
        return 1 < quantity <= 6
    ```

    **D. Correct and retest**

    Correct the implementation to meet the stated requirement. Record retest results separately and explain why you should repeat more than the single check that first failed.

??? success "Check your answer — test data and plan"
**A and B. A suitable planned set**

    | ID and test | Purpose | Data and classification | Expected result | Actual result before execution |
    |---|---|---|---|---|
    | Q1 Ordinary value | Normal accepted path | Integer `3`, valid | `True`; no unhandled exception | Not executed |
    | Q2 Below minimum | Lower rejection | Integer `0`, invalid boundary | `False`; no unhandled exception | Not executed |
    | Q3 Minimum | Inclusive lower limit | Integer `1`, valid boundary | `True`; no unhandled exception | Not executed |
    | Q4 Above minimum | Just inside lower limit | Integer `2`, valid boundary | `True`; no unhandled exception | Not executed |
    | Q5 Below maximum | Just inside upper limit | Integer `5`, valid boundary | `True`; no unhandled exception | Not executed |
    | Q6 Maximum | Inclusive upper limit | Integer `6`, valid boundary | `True`; no unhandled exception | Not executed |
    | Q7 Above maximum | Upper rejection | Integer `7`, invalid boundary | `False`; no unhandled exception | Not executed |
    | Q8 Wrong type | Inappropriate input | String `"three"`, erroneous and invalid | `False`; no unhandled exception | Not executed |

    **C. Results to compare with your execution**

    For the supplied faulty function, integers `0, 1, 2, 3, 5, 6, 7` return `False, False, True, True, True, True, False` respectively. Q3 therefore fails because `1` should be accepted. Q8 raises `TypeError`, failing the requirement to reject other types without an unhandled exception.

    Your record should describe the observed exception rather than substitute the expected return value. The other six rows in this selected set match their expectations.

    **D. One corrected implementation**

    ```python
    def quantity_allowed(quantity):
        if type(quantity) is not int:
            return False
        return 1 <= quantity <= 6
    ```

    This example interprets integer input as Python's exact `int` type, excluding Boolean values and all other types. State that convention when testing it.

    Rerun the complete selected set. The eight expected outcomes are `True, False, True, True, True, True, False, False` in Q1–Q8 order, without unhandled exceptions. Additional type cases, such as `3.0`, `True` and `None`, should also be rejected under this requirement.

    Repeating relevant checks helps detect unintended effects from the correction. Keep the original failure evidence and the corrected-version results distinct.

## Check your understanding

1. What makes test data valid or invalid?
2. Why can a boundary input belong to another category as well?
3. Why state the type as well as the value of an input?
4. What are the five specified elements of a test plan?
5. When should expected and actual results be recorded?
6. Why can rejection be a passed test?
7. Why retain an original failure after a successful retest?

??? success "Check your answer — understanding questions" 1. Whether the input meets or breaches the stated rules; classification depends on the requirement. 2. Boundary describes position relative to a limit. A value there can be either permitted or prohibited. 3. Integer `16` and string `"16"` are different inputs; conversion and acceptance depend on the interface rules. 4. Identify tests, describe purposes, identify test data, describe expected results and record actual results. 5. Set expectations from requirements before execution. Record actual outcomes from observation during execution. 6. Rejection is a pass when rejection is the required outcome and the specified handling occurs. 7. It preserves evidence of what failed, what changed and what the retest established.

## Revision checklist

- I can define valid, invalid, boundary and erroneous test data.
- I can explain why categories can overlap.
- I can select ordinary values and inputs at and around limits.
- I can create exact inputs from a stated requirement.
- I can explain the five specified test-plan elements.
- I can state precise expected results before execution.
- I can record actual values, errors and blocked or unexecuted checks honestly.
- I can judge pass/fail against the expectation, not the apparent success of an action.
- I can explain when a test plan is used and how it supports retesting.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-4-test-data-plan.md)

[Revisit Testing components](2-12-1-testing-components-learn.md) · [Revisit Testing methods](2-12-2-testing-methods-learn.md) · [Revisit Automation](2-12-3-automation-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.12.4 Test data and test plan, items 2.12.4.1–2.12.4.3, printed p. 19, PDF p. 28.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.12.4.1–2.12.4.3.

The specification establishes scope; the depth guide clarifies selection, creation and systematic recording. Scenarios, code and questions are original teaching material, not official assessment questions. Planned and hypothetical records are labelled separately from results students obtain by execution.
