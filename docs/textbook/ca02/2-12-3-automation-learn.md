---
title: 2.12.3 Automation
description: Explain the purpose and appropriate use of macros, scripts and functional testing tools, and how automation complements manual testing.
---

# 2.12.3 Automation

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-3-1-automation-methods.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Testing methods](2-12-2-testing-methods-learn.md) to review regression, unit and other testing purposes. Automation can support these methods; it does not replace deciding what needs testing.

## What you will learn

This page covers **2.12.3 Automation**, including the detailed requirement **2.12.3.1**. You will explain the purpose of:

- **Macros**.
- **Scripts**.
- **Functional testing tools**.

You will identify tasks suited to each approach, explain benefits and limitations, and recognise how automation can complement manual work.

## Start with a problem

A developer changes the validation in a booking service. Six age checks must be repeated, followed by the same booking and confirmation workflow. Similar checks will be needed after later changes.

Repeating every action by hand takes time and makes omissions possible. Automation can repeat defined actions consistently. However, repeating an incorrect procedure consistently does not make it correct. The developer must still choose suitable inputs and define expected outcomes.

## What automation does

### Explanation

**Automation** uses recorded actions, instructions or tools to carry out tasks with reduced manual intervention. In testing, it can prepare data, perform actions, compare results with expectations and record evidence.

| Benefit                       | How it can help                                               | Important condition                                                          |
| ----------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Efficiency                    | Repeats routine work without someone performing every action. | The saving must justify setup and maintenance effort.                        |
| Consistency                   | Follows the same defined procedure on repeated runs.          | The procedure must remain appropriate when the system changes.               |
| Accuracy of routine execution | Reduces some manual entry and comparison mistakes.            | Incorrect instructions or expectations can reproduce mistakes automatically. |
| Repeatability                 | Reruns relevant checks after changes.                         | Inputs, environment and starting state must be controlled.                   |
| Evidence collection           | Records outcomes and failures for investigation.              | Records must identify what was checked and what actually happened.           |

!!! warning "Common mistake — automated means correct"
Automation follows its instructions. It can submit the wrong data, check the wrong result or overlook a failure. A reliable automated check needs an appropriate procedure and a meaningful comparison with expected behaviour.

## Macros

### Explanation

A **macro** groups or records application actions so that they can be replayed. Depending on the application, macros may also be written or edited as instructions. They are often useful for repetitive tasks within an application.

For example, a spreadsheet macro could import a fixed-format test file, apply a consistent layout and prepare a results sheet. A recorded macro might replay a repeated data-entry sequence in a suitable application.

### When a macro is suitable

A macro can be a practical choice when the task follows a predictable sequence, the application supports it and the relevant layout or controls are stable. It can reduce repetitive work without requiring a separate general-purpose program.

### Limitations

Recorded actions can depend on selection, focus, cell positions or the arrangement of controls. If these change, the macro may act on the wrong location. Some macros are more robust because they use named objects or explicit checks, but that depends on their implementation.

!!! example "Worked example — preparing a test-results sheet"
A tester repeatedly prepares the same spreadsheet layout before a test session. A macro creates the column headings, formats the expected-result and actual-result columns, and adds a heading for the version under test.

    **Why automate?** The layout is repetitive and well defined, so replaying the preparation saves routine effort and keeps records consistent.

    **What still needs checking?** The tester must confirm the correct workbook and starting sheet, enter the actual version and avoid overwriting existing evidence.

    **What does this prove?** Successful preparation proves that the preparation task completed as checked. It does not prove that the software under test passed any test.

!!! warning "Common mistake — replayed clicks are a passed test"
A macro that opens a form and presses Submit has performed actions. Unless the outcome is checked, it has not established that the right record was saved or the expected response appeared.

## Scripts

### Explanation

A **script** is a sequence of instructions that automates a task. In testing, a script can prepare inputs, call a function, compare actual and expected results, and report mismatches.

Scripts are useful when checks can be expressed precisely and repeated with many inputs. They can also automate supporting tasks such as preparing controlled records or organising results.

### When a script is suitable

A script is often suitable for repeatable calculations, validation checks and data-driven tests. The same logic can process a table of test cases rather than requiring a separate manual procedure for each value.

### Limitations

Writing, checking and maintaining the script takes effort. Its expected results may be wrong, and changes to functions, interfaces or data can make old instructions unsuitable. A script's successful completion is not the same as every test passing.

!!! example "Worked example — repeat six age checks"
The requirement is to accept integer ages from **16 through 65 inclusive**. This simplified function and script deliberately use integer inputs only. Handling text, missing values and other types requires separate requirements and checks.

    ```python
    def age_allowed(age):
        return 16 <= age <= 65

    cases = [
        (15, False),
        (16, True),
        (17, True),
        (64, True),
        (65, True),
        (66, False),
    ]

    failures = 0
    for age, expected in cases:
        actual = age_allowed(age)
        passed = actual == expected
        if not passed:
            failures += 1
        status = "PASS" if passed else "FAIL"
        print(f"age={age}: expected={expected}, actual={actual}, {status}")

    print(f"Failures: {failures}")
    ```

    Expected output for this implementation:

    ```text
    age=15: expected=False, actual=False, PASS
    age=16: expected=True, actual=True, PASS
    age=17: expected=True, actual=True, PASS
    age=64: expected=True, actual=True, PASS
    age=65: expected=True, actual=True, PASS
    age=66: expected=False, actual=False, PASS
    Failures: 0
    ```

    The script supplies inputs, calls the function, compares results and reports evidence. It performs more than simply repeating actions.

### Reading the result correctly

There are two separate values to interpret:

- **Actual result:** what the function returned, such as `False` for age `15`.
- **Pass/fail decision:** whether that result matched the expectation.

Rejecting age `15` is a **pass**, because rejection is the required behaviour. A `False` return value does not automatically mean the test failed.

The six passes support confidence in six integer cases. They do not establish that the complete booking service works or that every possible input has been checked.

## Functional testing tools

### Explanation

A **functional testing tool** supports checking whether software behaviour matches requirements. Such tools can help perform actions, supply test data, compare outcomes and report failures. Some work through an application's user interface; others interact with functions or service interfaces. Their capabilities vary.

A tool might automate a booking workflow by opening the form, selecting a session, submitting a quantity and checking the confirmation. The essential feature is the check against expected behaviour, not merely the speed of the actions.

### When a functional testing tool is suitable

A tool can be useful for repeating important workflows after changes, particularly when several connected steps need checking. Reusable procedures and outcome checks can support consistent regression testing.

### Limitations

Tests require initial setup, controlled data and maintenance. Interface changes can invalidate recorded steps or control identifiers. Timing assumptions can make a check unreliable if it tries to inspect a result before processing has finished. A failure needs investigation: it might originate in the application, test instructions, data or environment.

!!! example "Worked example — a repeatable booking check"
The following is a **proposed tool-independent procedure**, not runnable syntax for a particular product and not a claim that a booking service has been tested.

    | Step | Automated action or check | Purpose |
    |---|---|---|
    | Prepare | Create a test session with sufficient capacity and a price of £8 per place. | Establish known conditions. |
    | Enter | Select that session and enter quantity `3`. | Supply controlled input. |
    | Submit | Submit the request once and wait for the defined completion condition. | Exercise the workflow without relying on an arbitrary pause. |
    | Check confirmation | Compare the displayed quantity and total with `3` and £24. | Verify an observable result. |
    | Check persistence | Verify one correct booking was saved, using an appropriate supported check. | Detect a misleading confirmation or duplicate record. |
    | Record | Store the outcome and relevant failure evidence. | Support later investigation. |
    | Restore | Remove or reset the test records as appropriate. | Prevent this run from distorting later tests. |

    A tool reporting that it clicked Submit is insufficient. The expected booking outcome must also be checked.

## Choosing an approach

The categories overlap. A functional testing tool may run scripts, and a macro can contain decision logic. Choose according to the task and available capabilities, rather than assuming each category can do only one thing.

| Task                                              | Reasonable approach                                        | Reason and condition                                                                                    |
| ------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Recreate a standard spreadsheet layout            | Macro                                                      | Repetitive application actions; protect existing evidence and control the starting location.            |
| Repeat a function check with many supplied values | Script                                                     | Expresses inputs, expectations and comparisons directly.                                                |
| Repeat a complete booking workflow after changes  | Functional testing tool                                    | Coordinates actions and outcome checks across the workflow; needs controlled data and maintained steps. |
| Explore an unfamiliar failure                     | Manual investigation, supported by automation where useful | The next action may depend on evidence that has not yet been anticipated.                               |
| Observe whether users understand a confirmation   | Manual usability observation                               | Replaying a workflow does not reproduce a person's understanding or confusion.                          |

## Make automation repeatable

### Explanation

An automated check is easier to interpret when each run starts from a known state. For a booking check, leftover bookings can reduce capacity or cause duplicate-identifier errors, producing different results on later runs.

Use the following sequence:

1. State the required behaviour and expected outcomes.
2. Choose representative test data and prepare the environment.
3. Establish a known starting state.
4. Run the automated actions and comparisons.
5. Record actual outcomes, failures and the version tested.
6. Investigate mismatches and correct the appropriate cause.
7. Restore test data and repeat relevant checks after changes.

!!! warning "Common mistake — change the expectation to remove a failure"
If an expected acceptance becomes an actual rejection, first compare both with the requirement. The application may be wrong, or the test may be wrong. Altering the expectation merely to produce PASS hides the mismatch rather than explaining it.

## Combine automated and manual work

Automation is particularly useful for stable, repeated checks with clear expectations. Manual work remains important for deciding what to test, evaluating early ideas, observing usability and investigating unexpected behaviour.

A team might run automated calculation and booking checks after each relevant change, then ask representative users to try a revised interface. The automated results help check repeatable behaviour; observation supplies different evidence about whether users can operate the service effectively.

The initial cost also matters. Automating a one-off changing task may require more effort than performing it manually. Repeated use can justify setup, but maintenance must be included in the judgement.

## Your turn

!!! question "Your turn — use and evaluate automation"
**A. Run the script**

    Run the age-checking script and compare its actual output with the expected output. Then temporarily change the function's lower comparison from `16 <= age` to `16 < age`.

    Predict which case should fail, rerun the script and record the result. Restore the correct condition and rerun it again. Explain why rejecting age `15` is a pass but rejecting age `16` is a failure.

    **B. Select an approach**

    Recommend a macro, script, functional testing tool or manual approach for each task. Justify the choice and state one limitation.

    1. Prepare the same spreadsheet headings and formatting each week.
    2. Check a calculation against 200 supplied input–output pairs.
    3. Repeat a booking and confirmation workflow after a software change.
    4. Find out why new users misunderstand the cancellation screen.

    **C. Improve a weak automated check**

    A recorded procedure clicks Submit and reports “passed” if no error interrupts the procedure. It uses the same test booking on every run and never removes it.

    Identify three improvements and explain the evidence each would provide or protect.

??? success "Check your answer — automation activities"
**A. Script results**

    With the correct function, all six cases pass. Changing the lower condition to `16 < age` incorrectly rejects age `16`, producing one failure. The other five supplied cases still match their expectations. Restoring the inclusive comparison returns the failure count to zero.

    Age `15` should be rejected, so `False` matches its expectation. Age `16` should be accepted, so `False` is a mismatch for that case. Pass/fail depends on the requirement, not whether the return value is `True`.

    **B. Possible choices**

    | Task | Choice and reason | Limitation |
    |---|---|---|
    | Spreadsheet preparation | Macro: repeats defined application actions. | Changed selections or layout can affect recorded actions. |
    | 200 calculation checks | Script: iterates through data and compares actual with expected results. | Expectations and script logic need checking and maintenance. |
    | Booking workflow | Functional testing tool: repeats connected actions and checks outcomes. | Changes to controls, environment or test data can break checks. |
    | Cancellation confusion | Manual usability observation: reveals how intended users interpret the screen. | Representative users and careful observation require effort. |

    Other choices may be defensible if the available tool supports the task and the justification addresses its limitations.

    **C. Improvements**

    - Add explicit comparisons with expected confirmation and saved-record outcomes. Completed clicks alone do not establish correct behaviour.
    - Prepare and reset controlled test records. Leftover bookings must not change capacity or create duplicates on later runs.
    - Record actual values, the tested version and failure evidence. This supports investigation rather than an unexplained pass label.

    Also ensure the procedure waits for meaningful completion conditions and uses a suitable test environment.

## Check your understanding

1. What is the purpose of a macro?
2. What can a testing script do beyond replaying actions?
3. Why is a functional tool's successful click insufficient evidence of a successful booking?
4. How can retained test data make repeated runs misleading?
5. Why might automation be useful for regression testing?
6. Give one reason to retain manual testing or observation.

??? success "Check your answer — understanding questions" 1. Group or record application actions so a defined sequence can be repeated with less manual effort. 2. Prepare inputs, call components, compare actual and expected results, and report mismatches. 3. The request may fail or save incorrect data after the click. Check the expected outcome as well as the action. 4. Earlier records may alter available capacity, identifiers or other starting conditions, so later runs no longer perform an equivalent check. 5. Relevant established checks can be repeated consistently after changes, helping reveal unintended effects. 6. Manual investigation can follow unexpected evidence, and usability observation can reveal human difficulties that a scripted workflow does not reproduce.

## Revision checklist

- I can explain the purpose of macros, scripts and functional testing tools.
- I can identify appropriate tasks for each approach.
- I can explain benefits in efficiency, consistency and routine accuracy.
- I can distinguish completing actions from verifying outcomes.
- I can interpret actual results separately from pass/fail decisions.
- I can explain the need for controlled data, a known starting state and maintained checks.
- I can explain when automation is worth the setup and maintenance effort.
- I can explain how automation complements manual testing and observation.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-3-1-automation-methods.md)

[Revisit Testing methods](2-12-2-testing-methods-learn.md) · [Revision reference: test data and test plan](../../ca102-intro-to-programming/2-12-testing/2-12-4-test-data-plan.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.12.3 Automation, item 2.12.3.1, printed p. 19, PDF p. 28.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.12.3.1.

The specification establishes scope; the depth guide clarifies appropriate uses, benefits and the relationship with manual processes. Scenarios, code and questions are original teaching material, not official assessment questions. The booking-tool procedure is illustrative and has not been executed against a booking service.
