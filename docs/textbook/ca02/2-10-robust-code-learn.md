---
title: 2.10 Robust code
description: Understand robust behaviour, trace and diagnose syntax, runtime and logic errors, and correct faults using evidence and retesting.
---

# 2.10 Robust code

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-10-robust-code/2-10-0-robust-code.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**. Trace the code before running it so that you have a prediction to compare with the evidence.

## What you will learn

This page covers all five aspects of **2.10 Robust code**.

| Reference | Focus                                                                                           |
| --------- | ----------------------------------------------------------------------------------------------- |
| 2.10.1    | Handling unexpected inputs and terminations, and producing specific, meaningful error messages. |
| 2.10.2    | Debugging: locating and correcting errors, and when it is used.                                 |
| 2.10.3    | How debugging contributes to robust solutions.                                                  |
| 2.10.4    | Locating errors in code.                                                                        |
| 2.10.5    | Correcting errors in code.                                                                      |

You will use Python examples to investigate syntax, runtime and logic errors. These categories clarify debugging; practical examples support the specification's requirements rather than introduce extra numbered aspects.

## Start with a problem

An activity centre's booking program works when a customer enters `3` places. It crashes when someone enters `three`, accepts zero places and displays “Booking confirmed” even when saving fails.

Successful processing of one ordinary input is insufficient. The program must handle foreseeable problems in a controlled way, protect the intended outcome and tell the user what happened. Developers also need a systematic way to locate and correct the faults behind these behaviours.

## 2.10.1 Characteristics of robust code

### Explanation

**Robust code** responds appropriately when conditions differ from the normal successful case. It handles unexpected input and failures without needlessly losing control or misleading the user.

Robustness does not mean that every request must succeed or that every possible interruption can be prevented. Sometimes the correct behaviour is to reject input, stop an operation safely or report that the requested result could not be completed.

### Handle unexpected inputs

Input may be missing, wrongly typed, outside a permitted range or unsuitable for the operation. Check it against the actual requirement before relying on it.

For these examples, the booking rule permits a whole-number quantity from **1 through 6 inclusive**. Input is supplied as text, as it would be by Python's `input()` function.

!!! example "Worked example — convert, validate and respond"

````python
def read_quantity(text):
try:
quantity = int(text)
except ValueError:
return None, "Enter a whole number from 1 to 6."

        if not 1 <= quantity <= 6:
            return None, "Quantity must be from 1 to 6."

        return quantity, ""
    ```

    | Text input | Returned quantity | Returned message |
    |---|---|---|
    | `"3"` | `3` | Empty string: no error |
    | `"three"` | `None` | Enter a whole number from 1 to 6. |
    | `""` | `None` | Enter a whole number from 1 to 6. |
    | `"0"` | `None` | Quantity must be from 1 to 6. |
    | `"7"` | `None` | Quantity must be from 1 to 6. |

    Conversion can fail before a range comparison is possible. The exception handler deals with unsuitable numeric text; the later condition deals with converted values outside the allowed range.

    The caller must check whether the returned quantity is `None` and respond appropriately. Returning an error message does not display it automatically or prevent the caller from ignoring it.

This function deliberately expects a string. It is not a general validator for arbitrary Python objects. Its conversion rule also accepts text such as `" 3 "`; stricter formatting would require a stated requirement and an additional check.

!!! warning "Common mistake — replace invalid input with a plausible value"
Silently turning `three` into quantity `1` could create the wrong booking. Reject or clarify unacceptable input as required; do not disguise it as a successful request.

### Handle unexpected terminations

An operation may be interrupted by a lost connection, unavailable device, failed file access or application failure. A program should handle recoverable failures where possible and avoid claiming success when the operation did not complete.

| Situation                              | Appropriate response to consider                                              | Why it matters                                                                     |
| -------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| A file cannot be opened                | Explain that the operation failed and allow an appropriate next action.       | The program should not proceed as though the file was read or saved.               |
| A connection fails during saving       | Report the uncertainty or failure according to the available evidence.        | Blindly claiming success or retrying can produce misleading or duplicate outcomes. |
| An operation leaves incomplete changes | Use a design that can restore a consistent state or identify incomplete work. | Later processing should not treat a partial operation as complete.                 |
| Resources are no longer needed         | Release them through suitable cleanup mechanisms.                             | Open files and other resources should not be left unnecessarily in use.            |

!!! example "Worked example — report a failed file operation"
```python
def write_summary(path, summary):
try:
with open(path, "w", encoding="utf-8") as file:
file.write(summary)
except OSError:
return False, "The summary could not be saved. Check the location and access permissions."

        return True, "Summary saved."
    ```

    The `with` statement arranges for the file to be closed when the block exits, including ordinary exception unwinding. The success result is returned only after the write and close complete without an `OSError`.

    This is a simple example that writes or replaces a summary file. It does **not** guarantee that an existing file remains intact if writing fails part-way through, or protect against a power cut. Protecting important existing data requires a more careful saving and recovery design.

A forced process termination or power loss may prevent application code from running at all. Exception handling alone cannot guarantee recovery from every interruption. Design and test for the failures that matter to the application, and be clear about the limits of the protection.

### Produce specific and meaningful error messages

An error message should identify the problem in terms the intended user can understand and, where possible, give an appropriate next action.

| Weak message           | More useful message                                                          | Improvement                                                                               |
| ---------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| “Invalid”              | “Quantity must be from 1 to 6.”                                              | Identifies the field and permitted range.                                                 |
| “Error 17”             | “The summary could not be saved. Check the location and access permissions.” | Explains the failed task and a relevant check.                                            |
| “Something went wrong” | “Booking could not be confirmed. Check its status before trying again.”      | Avoids claiming success and helps prevent an unsafe repeat when the outcome is uncertain. |

A useful message must also be truthful. Do not state “No booking was saved” if a lost response leaves the save outcome unknown. Detailed diagnostic information can help developers investigate, but users should not have to interpret a raw traceback to understand their next step.

## 2.10.2 The debugging process

### Explanation

**Debugging** is the process of locating and correcting errors in code. It is used during development and when later testing, reports or operation reveal a fault.

A symptom tells you that observed behaviour differs from expected behaviour. It does not necessarily identify the cause. Debugging uses evidence to move from the symptom to the faulty instruction, condition or assumption.

| Stage                  | Action                                             | Useful evidence                                                   |
| ---------------------- | -------------------------------------------------- | ----------------------------------------------------------------- |
| Establish the mismatch | State the expected and actual behaviour.           | Requirement, input and observed output or exception.              |
| Reproduce it           | Find a controlled case that shows the fault.       | Repeatable inputs and starting conditions.                        |
| Narrow the cause       | Trace execution and inspect relevant values.       | Trace table, traceback, breakpoint or focused diagnostic output.  |
| Correct the cause      | Make a justified change.                           | Explanation of why the original code was wrong.                   |
| Verify the change      | Repeat the failing case and relevant other checks. | Correct results plus evidence that related behaviour still works. |

A **breakpoint** pauses execution at a selected location. Stepping through code and inspecting variables can reveal where values or decisions first diverge from expectations. Diagnostic output can also help, but should be focused rather than added randomly throughout the program.

### Recognise the kind of error

| Category | Description                                                         | Example                                              | How it may be located                                                       |
| -------- | ------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------- |
| Syntax   | Code does not follow the language's grammar.                        | Missing colon after an `if` condition.               | Read the parser's location and inspect the surrounding statement.           |
| Runtime  | A failure occurs while an instruction is executed.                  | Converting `"three"` with `int()`.                   | Read the exception and traceback, then inspect the actual inputs and state. |
| Logic    | Code runs but produces behaviour inconsistent with the requirement. | Rejecting the permitted minimum with `quantity > 1`. | Compare results with expectations and trace decisions.                      |

A reported location is a starting point, not always the root cause. For example, a missing bracket on one line can affect how the next line is parsed.

!!! warning "Common mistake — no exception means no fault"
A program can run normally and still calculate the wrong fee, omit a record or accept an invalid quantity. Logic errors require comparison with expected behaviour.

## 2.10.3 How debugging supports robustness

### Explanation

Debugging contributes to robustness by removing faults that cause incorrect processing, uncontrolled failure or misleading feedback. For example, tracing a rejected valid quantity can reveal a faulty boundary comparison; investigating a conversion exception can reveal missing input handling.

Testing and debugging are connected but different:

- **Testing** supplies checks and observations that may reveal a mismatch.
- **Debugging** investigates that mismatch and corrects its cause.
- **Retesting** checks whether the correction resolved the problem; relevant regression checks look for unintended effects elsewhere.

Adding an exception handler is not a universal correction. A handler that ignores every error can conceal a programming defect and leave processing incomplete. Handle expected recoverable failures specifically, preserve useful diagnostic evidence and avoid reporting success after failure.

## 2.10.4 Locating errors in code

!!! example "Worked example — trace a wrong total"
Requirement: calculate the fee for **all** quantities in a supplied list, charging £8 per place. The code contains a logic error.

    ```python
    def total_fee(quantities):
        total = 0
        for index in range(len(quantities) - 1):
            total += quantities[index] * 8
        return total
    ```

    Use `[2, 3, 1]`. The expected total is `(2 + 3 + 1) × 8 = £48`.

    | Point | Index | Quantity processed | Total |
    |---|---|---|---|
    | Initialisation | — | — | 0 |
    | First iteration | 0 | 2 | 16 |
    | Second iteration | 1 | 3 | 40 |
    | Loop ends | — | Last quantity `1` was not processed | 40 |

    `len(quantities) - 1` is `2`. Python's `range(2)` supplies indices `0` and `1`, so index `2` is omitted. The first divergence is the missing final iteration, not the addition or multiplication.

    A breakpoint inside the loop, or temporary output of `index` and `total`, would help confirm this trace.

!!! example "Worked example — locate a runtime failure"
The statement `quantity = int(text)` raises `ValueError` when `text` is `"three"`.

    The traceback identifies where conversion failed. Inspecting `text` explains why that instruction could not complete. The correction needs to address unacceptable input and the required response, rather than merely move the same conversion to another line.

## 2.10.5 Correcting errors in code

!!! example "Worked example — correct the loop and retest"
Iterate directly over every supplied quantity:

    ```python
    def total_fee(quantities):
        total = 0
        for quantity in quantities:
            total += quantity * 8
        return total
    ```

    | Input | Expected total | Reason for the check |
    |---|---|---|
    | `[2, 3, 1]` | 48 | Repeats the case that exposed the fault. |
    | `[1]` | 8 | Checks that a one-item list is processed. |
    | `[]` | 0 | Checks the stated total for no supplied quantities. |

    The corrected loop includes every item and avoids unnecessary indexing. These checks concern the summing function, which assumes its supplied quantities are already acceptable integers. Input validation needs separate checks at the relevant boundary.

A correction should match the cause and preserve the requirements. Changing the expected total to £40 would hide the fault rather than fix it. Likewise, removing validation to stop an error message could make the system less robust.

## Your turn

!!! question "Your turn — locate, correct and explain"
**A. Syntax fault**

    Identify and correct the syntax error below. Explain why the original cannot run successfully.

    ```python
    if quantity < 1
        print("Quantity must be at least 1.")
    ```

    **B. Logic fault**

    The following function should accept integer quantities from 1 through 6 inclusive. For this exercise, inputs are already integers.

    ```python
    def quantity_allowed(quantity):
        return 1 < quantity <= 6
    ```

    Predict results for `0, 1, 2, 6, 7`. Compare them with the requirement, identify the incorrect condition and correct it. Run the original and corrected versions, recording the results separately.

    **C. Robust input handling**

    Run `read_quantity` from the worked example with `"1"`, `"6"`, `"0"`, `"7"` and `"three"`. Explain the different roles of conversion handling and range checking. Describe what the caller must do with an error result.

    **D. Failure and feedback**

    A program catches a save error but still displays “Booking confirmed”. Explain the fault, propose more appropriate feedback and identify what evidence is needed before a retry can be considered safe.

??? success "Check your answer — debugging activities"
**A. Syntax correction**

    ```python
    if quantity < 1:
        print("Quantity must be at least 1.")
    ```

    The colon is required after the `if` condition. This corrected fragment assumes `quantity` has already been defined with a suitable value.

    **B. Logic correction**

    The original returns `False, False, True, True, False`. Quantity `1` is incorrectly rejected. Use:

    ```python
    def quantity_allowed(quantity):
        return 1 <= quantity <= 6
    ```

    The corrected results are `False, True, True, True, False`. The inclusive lower comparison matches the requirement. Retesting both limits and the outside values helps check that the correction preserves other behaviour.

    **C. Input handling**

    `"1"` and `"6"` return accepted quantities with empty error messages. `"0"` and `"7"` convert successfully but produce a range error. `"three"` produces the whole-number message because conversion raises `ValueError`.

    The caller should identify the `None` result, present the message and avoid continuing with a booking quantity until acceptable input is available or the operation is cancelled.

    **D. Failure and feedback**

    The success message misrepresents the outcome. Report that confirmation could not be completed and give an appropriate next action. If the save outcome is uncertain, inspect the booking status or other reliable evidence before retrying; an automatic repeat could create a duplicate. Handling an exception without preserving a truthful result is insufficient.

## Check your understanding

1. What are the three specified characteristics of robust code?
2. How do syntax, runtime and logic errors differ?
3. What is the difference between discovering a failed test and debugging its cause?
4. Why inspect actual variable values when locating a fault?
5. Why should an error message be specific and truthful?
6. Why repeat other relevant checks after correcting an error?
7. Can exception handling protect against every unexpected termination? Explain.

??? success "Check your answer — understanding questions" 1. Handles unexpected inputs, handles unexpected terminations, and produces specific and meaningful error messages. 2. Syntax errors break language grammar; runtime errors occur during execution; logic errors produce behaviour inconsistent with requirements even when execution completes. 3. A failed test shows a mismatch. Debugging locates and corrects the code responsible for it. 4. Values reveal what the program actually received and processed, allowing comparison with the expected trace. 5. Users need to understand the failed task and a suitable next step without being misled about completion. 6. A change can affect previously working behaviour. Relevant regression checks help detect those effects. 7. No. Forced termination or power loss may prevent handlers from running. Recovery and data protection need appropriate design as well as local error handling.

## Revision checklist

- I can explain all three characteristics in 2.10.1.
- I can distinguish conversion failure from a value outside an allowed range.
- I can explain controlled failure without claiming every interruption is recoverable.
- I can propose specific, meaningful and truthful error messages.
- I can explain debugging as locating and correcting errors.
- I can distinguish syntax, runtime and logic errors.
- I can trace code and use evidence to locate the cause of a mismatch.
- I can correct an error and justify the change against requirements.
- I can explain how debugging, retesting and regression checks support robustness.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-10-robust-code/2-10-0-robust-code.md)

[Related textbook page: Testing methods](2-12-2-testing-methods-learn.md) · [Related textbook page: Test data and test plan](2-12-4-test-data-and-test-plan-learn.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), Topic 2.10 Robust code, items 2.10.1–2.10.5, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.10.1–2.10.5.

The specification establishes scope; the depth guide clarifies syntax, runtime and logic errors and practical tracing and correction. Scenarios, code, activities and questions are original teaching material, not official assessment questions. Code examples state their input assumptions and do not claim to implement a complete production booking system.
````
