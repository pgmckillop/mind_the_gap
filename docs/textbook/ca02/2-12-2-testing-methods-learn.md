---
title: 2.12.2 Testing methods
description: Understand, select and apply testing methods, considering their purposes, benefits, drawbacks and appropriate uses.
---

# 2.12.2 Testing methods

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-2-1-testing-methods.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Testing components](2-12-1-testing-components-learn.md) to review why individual parts and the complete service both need checking.

## What you will learn

This page covers **2.12.2 Testing methods**:

- **2.12.2.1:** definitions, purposes, benefits, drawbacks and appropriate uses of the specified methods.
- **2.12.2.2:** applying testing methods to practical situations.

You will consider concept, unit, boundary, integration, performance, system, acceptance, usability, regression, load/stress, closed box and open box testing.

## Start with a problem

An activity centre's booking service calculates the correct fee when its calculation function is called directly. However, the complete service sometimes saves the wrong quantity, responds slowly during busy periods and leaves customers unsure whether a booking succeeded.

One test cannot answer every question. The developer needs to check individual calculations, connections, response times and the user's experience. Choosing a method begins with identifying **what evidence is needed**.

## Methods answer different questions

### Explanation

A testing method provides an approach to investigating a solution. Methods are not all separate stages in a compulsory sequence. Some describe the extent of the software being checked, some describe the purpose of a test, and others describe the information used to design it.

For example, a test can check a connection between components, use a boundary value and be designed without reading the source code. It therefore combines integration, boundary and closed box approaches.

!!! note "Evidence makes a test useful"
State the requirement or question, prepare the environment and inputs, describe the procedure, and identify the expected result before execution. Record actual evidence and compare it with that expectation. A procedure written on paper is a proposed test; it is not evidence that the software has passed.

## Concept testing

### Explanation

**Concept testing** evaluates an idea or proposed approach before committing to full development. A prototype, mock-up or limited demonstration can help establish whether the proposed solution addresses a real need.

For the activity centre, staff could try a booking-screen prototype and discuss whether its proposed workflow supports their work. The purpose is to expose unsuitable assumptions early, when changes are less disruptive.

- **Benefit:** identifies problems in the proposed approach before extensive implementation.
- **Drawback:** a prototype may omit real processing, data and infrastructure, so success does not establish production reliability or performance.
- **When used:** early development, or when evaluating a substantial proposed change.

!!! example "Worked example — testing a booking concept"
Give reception staff a prototype showing how they would move a booking to another session. Ask them to demonstrate the steps and explain whether the proposed process meets their operational needs.

    Record missing information and workflow problems. A favourable response supports the proposed concept, but does not prove that a database update or payment transfer will work.

## Unit testing

### Explanation

**Unit testing** checks a small software component, such as a function, in isolation. Controlled inputs and predictable dependencies help identify whether that component performs its own role.

- **Benefit:** failures can often be located precisely, supporting early correction.
- **Drawback:** controlled substitutes may not behave exactly like real dependencies; connections and complete workflows remain untested.
- **When used:** while developing or changing individual software components, and during later repeated checking.

!!! example "Worked example — checking a calculation unit"
Call a fee function with three places at £8 each. The expected return value is `24`.

    Compare the actual return value with `24`. This checks the calculation for those inputs. It does not establish that the booking screen sends quantity `3` or that the database saves the result correctly.

## Boundary testing

### Explanation

**Boundary testing** checks behaviour at and around limits. Conditions such as “at least 16” or “no more than 65” are vulnerable to incorrect operators and off-by-one errors.

- **Benefit:** targets faults close to transitions between accepted and rejected values.
- **Drawback:** does not cover every possible input, requirement or processing fault.
- **When used:** when a requirement defines limits for values, sizes, counts or similar conditions.

!!! example "Worked example — an inclusive age range"
The requirement is: **accept an integer age from 16 through 65 inclusive**. Values outside that range must be rejected.

    | Input age | Position relative to a limit | Expected result |
    |---|---|---|
    | 15 | Just below the lower limit | Reject |
    | 16 | At the lower limit | Accept |
    | 17 | Just above the lower limit | Accept |
    | 64 | Just below the upper limit | Accept |
    | 65 | At the upper limit | Accept |
    | 66 | Just above the upper limit | Reject |

    If age `16` is rejected, the implementation may have used `age > 16` where `age >= 16` was required. Investigate the code rather than assuming the cause from the result alone.

    These integer checks do not establish correct handling of text, missing values or other input types. Those require additional checks against the stated requirements.

## Integration testing

### Explanation

**Integration testing** checks interactions between connected components. It investigates whether information crosses boundaries correctly and whether the connected parts cooperate as intended.

- **Benefit:** reveals mismatched fields, formats, calls and data transfers that isolated checks can miss.
- **Drawback:** several connected parts can make the source of a failure harder to isolate; suitable dependencies and test data are needed.
- **When used:** as components are connected or their interfaces change.

!!! example "Worked example — a screen connects to storage"
Submit a booking with session `S104` and quantity `3`. Retrieve the saved record and compare both fields with the submitted values.

    A correct fee-function unit test cannot establish that this connection works. The screen might send the wrong field name, or the storage component might receive a different quantity.

## Performance testing

### Explanation

**Performance testing** measures characteristics such as response time, throughput and resource use against stated requirements. **Throughput** is the amount of work completed in a given period.

- **Benefit:** supplies measurable evidence about whether performance requirements are met.
- **Drawback:** unrealistic workloads or different hardware can make results misleading; a suitable environment takes effort to prepare.
- **When used:** when checking performance requirements during development and before deployment, and after relevant changes.

!!! example "Worked example — a measurable response requirement"
The agreed requirement is that at least 95% of booking submissions complete within two seconds under a defined workload of 100 concurrent users.

    Run the specified workload in a representative test environment. Record individual response times and calculate the proportion meeting the two-second limit. Record errors as well; a rapid error response is not evidence of a successful booking.

    Do not substitute an average response time for this requirement: an average alone does not show what proportion met the limit. This is a proposed test, not a claim that the service has achieved the target.

## System testing

### Explanation

**System testing** checks the complete integrated system against its system requirements. It goes beyond one connection to examine complete processing and relevant failure behaviour.

- **Benefit:** can expose end-to-end faults that smaller checks do not reveal.
- **Drawback:** needs a sufficiently complete system and environment, and failures may involve several components.
- **When used:** once a usable integrated system or substantial integrated release is available.

!!! example "Worked example — the complete booking workflow"
Select a session, book three £8 places, save the booking, display confirmation and retrieve the attendance list.

    Expected evidence includes a £24 fee, one correct saved booking and the booking appearing once on the correct session list. Also check specified failure behaviour, such as avoiding a success message when saving fails.

## Acceptance testing

### Explanation

**Acceptance testing** evaluates whether the solution meets agreed acceptance criteria and stakeholder needs. It supplies evidence for an acceptance decision, often involving the client or intended users.

- **Benefit:** connects evaluation to agreed outcomes and the stakeholder's intended use.
- **Drawback:** vague criteria, unrepresentative tasks or limited coverage can produce a weak acceptance decision.
- **When used:** when deciding whether a release or deliverable is acceptable, including staged deliveries where appropriate.

!!! example "Worked example — checking an agreed outcome"
An acceptance criterion requires reception staff to retrieve the correct attendance list for a selected session, including confirmed bookings only.

    Ask the stakeholder to perform that task using controlled records containing both confirmed and cancelled bookings. Compare the list with the agreed expected contents and record the decision.

    A personal impression that the system “looks fine” is weaker evidence than a recorded comparison with the criterion.

## Usability testing

### Explanation

**Usability testing** investigates how effectively intended users can complete tasks. Observations may include completion, errors, time taken and points of confusion.

- **Benefit:** reveals difficulties that technically correct processing may conceal.
- **Drawback:** recruiting representative users and observing them takes effort; coaching or leading questions can distort the evidence.
- **When used:** with early designs, prototypes and working versions as the user experience develops.

!!! example "Worked example — observing a customer task"
Ask a representative user to change a booking date without coaching. Observe whether they find the control, understand the confirmation and complete the intended change.

    Record difficulties and task outcomes. Asking only whether the colours are attractive would not establish that the workflow is usable. A system can pass a functional check while users still struggle to operate it.

## Regression testing

### Explanation

**Regression testing** repeats relevant existing checks after a change to detect unintended effects on previously working behaviour.

- **Benefit:** helps reveal faults introduced elsewhere by a correction or new feature.
- **Drawback:** results depend on the quality and coverage of the retained tests; maintaining and running them costs effort.
- **When used:** after changes to code, configuration, dependencies or other relevant parts of the solution.

!!! example "Worked example — a pricing change affects refunds"
After adding a new discount rule, check that rule directly. Then repeat relevant existing fee, refund and confirmation checks.

    Correct discounted fees do not establish that refunds remain correct. Retesting the changed feature and checking for unintended effects serve related but distinct purposes.

## Load and stress testing

### Explanation

**Load testing** examines behaviour under a stated workload, including expected and peak operating demands. **Stress testing** pushes beyond expected operating limits, or reduces available resources, to investigate limits, failure behaviour and recovery.

- **Benefit:** reveals capacity problems, deterioration under demand and potentially unsafe failure or recovery behaviour.
- **Drawback:** generating realistic demand and interpreting the results require suitable infrastructure; disruptive tests need an isolated environment.
- **When used:** when checking capacity and resilience requirements, particularly before periods of heavy use or after substantial changes.

!!! example "Worked example — bookings open at nine o'clock"
**Load:** simulate the agreed peak workload of 100 concurrent users and measure response times, completed bookings and errors.

    **Stress:** increase demand beyond the expected peak in controlled steps. Observe where requirements cease to be met, whether failures are handled as specified, and whether service recovers after demand falls.

    Record the conditions and evidence. Do not generate disruptive traffic against a live service used by customers.

Load and stress testing overlap with performance testing, but their focus is the effect of demand or constrained resources. A light-workload timing check does not establish peak-load capacity.

## Closed box testing

### Explanation

**Closed box testing** designs checks from externally observable inputs, outputs and requirements, without relying on internal code structure. It is also commonly called black-box testing.

- **Benefit:** focuses on required behaviour and can be designed without access to source code.
- **Drawback:** hidden paths may remain untested; incorrect or incomplete requirements can weaken the checks.
- **When used:** wherever observable behaviour can be compared with expectations, from individual components to complete services.

!!! example "Worked example — use the requirement"
Without reading the validation code, submit ages `15`, `16`, `65` and `66`. Expect rejection, acceptance, acceptance and rejection respectively.

    This combines closed box design with boundary testing. Closed box does not mean testing without understanding the requirements.

## Open box testing

### Explanation

**Open box testing** uses knowledge of internal code structure, decisions and paths to design checks. It is also commonly called white-box testing.

- **Benefit:** helps identify branches or paths that have not been exercised.
- **Drawback:** requires structural knowledge, and exercising code does not prove that it implements the right requirements.
- **When used:** when source code or equivalent internal information is available and structural coverage needs investigation.

!!! example "Worked example — use the decisions in the code"
Consider this simplified function, which assumes its input is an integer:

    ```python
    def age_allowed(age):
        if age < 16:
            return False
        if age > 65:
            return False
        return True
    ```

    Reading the code identifies three return paths. Inputs `15`, `66` and `30` exercise lower rejection, upper rejection and acceptance.

    Boundary checks such as `16` and `65` remain useful for confirming the requirement. The same input can support more than one testing purpose. These tests do not establish handling of non-integer input.

!!! warning "Common mistake — open box means changing the code until a test passes"
Open box describes using internal knowledge to design checks. Correcting a fault is development work; the method still needs expected results and evidence.

## Distinguish commonly confused methods

| Methods                     | Difference in the question being asked                                                                                                  |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Unit and integration        | Does this part work separately, or do connected parts exchange information correctly?                                                   |
| Integration and system      | Does a connection work, or does the complete integrated system meet its requirements?                                                   |
| System and acceptance       | Does the system satisfy system requirements, or is it acceptable against agreed stakeholder criteria?                                   |
| Acceptance and usability    | Does it meet agreed acceptance criteria, or can intended users operate it effectively? Usability criteria may contribute to acceptance. |
| Performance and load/stress | What measured performance is achieved, and how does behaviour change under defined or excessive demand?                                 |
| Closed box and open box     | Are tests designed from observable requirements or internal structure? Both need expected behaviour.                                    |

## Your turn

!!! question "Your turn — apply testing methods"
**A. Run a small check**

    Copy the `age_allowed` function into Python. Call it separately with `15, 16, 17, 64, 65, 66` and compare each return value with the expected results in the boundary table. Record actual results and pass/fail decisions. Explain how your work uses unit, boundary and closed box testing. Use the code to identify its three return paths as an open box exercise.

    **B. Design a connected check**

    A booking form must save the chosen session and quantity. Describe an integration test with inputs, steps, expected stored values and evidence. Explain how you would extend it into a system test and an acceptance check.

    **C. Select methods**

    Choose a suitable method for each question and justify it:

    1. Is the proposed booking workflow useful before full development?
    2. Can customers amend a booking without help?
    3. Does a pricing change accidentally break refunds?
    4. Are response requirements met at the expected peak demand?
    5. What happens when demand exceeds the expected limit?

    **D. Interpret evidence**

    A developer reports that every internal branch was exercised and concludes that the solution must meet every user requirement. Explain why further checks are needed.

??? success "Check your answer — apply testing methods"
**A. Expected results**

    | Age | Expected return |
    |---|---|
    | 15 | `False` |
    | 16 | `True` |
    | 17 | `True` |
    | 64 | `True` |
    | 65 | `True` |
    | 66 | `False` |

    Calling the function separately is a unit check. Selecting values on and around the limits is boundary testing. Deriving expectations from the age rule without depending on the code is closed box testing. Inspecting the code to choose inputs for its three return paths is open box testing. Your actual-results record must come from your own execution; the table above supplies expectations.

    **B. Connected check**

    Submit session `S104` with quantity `3`. Retrieve the saved booking and verify that these values are stored together correctly. Record the request and retrieved record. Extend this to a complete booking, confirmation and attendance-list workflow for system testing. For acceptance, have the stakeholder evaluate the required outcomes against agreed criteria using controlled records.

    **C. Suitable methods**

    1. Concept testing: evaluates the proposed approach before full implementation.
    2. Usability testing: observes representative users completing the task without coaching.
    3. Regression testing: repeats relevant refund checks after the change.
    4. Load testing with performance measurements: checks defined peak demand against response requirements.
    5. Stress testing: investigates behaviour beyond expected operating limits and subsequent recovery.

    **D. Interpreting evidence**

    Structural coverage shows which code was exercised, not whether every required behaviour exists or is correct. Incorrect requirements, missing features, interface faults, unsuitable performance and usability problems can remain. Use requirement-based checks and other relevant methods alongside structural evidence.

## Check your understanding

1. Why can one test belong to more than one method?
2. What does a unit-test pass leave unproven about the complete service?
3. Why test just outside an allowed range as well as at its limits?
4. How does acceptance testing differ from usability testing?
5. Why repeat earlier tests after a change?
6. What distinguishes stress testing from testing under expected load?
7. What information is used to design closed box and open box checks?

??? success "Check your answer — understanding questions" 1. Methods describe different features of a test, such as its scope, purpose and design basis. An integration check can also use boundary inputs and a closed box approach. 2. Connections, real dependencies and complete user outcomes remain unproven. 3. Outside values check rejection near the transition; at-limit values check whether inclusive or exclusive limits are implemented correctly. 4. Acceptance evaluates agreed stakeholder criteria; usability investigates how intended users complete tasks. Usability can be one acceptance consideration. 5. A change can unintentionally affect previously working behaviour elsewhere. 6. Stress testing goes beyond expected operating limits or constrains resources to investigate limits, failure and recovery. 7. Closed box uses observable requirements and inputs/outputs; open box uses internal structure as well as expected behaviour.

## Revision checklist

- I can define every method listed in 2.12.2.1.
- I can explain each method's purpose, benefits, drawbacks and appropriate use.
- I can distinguish unit, integration, system and acceptance testing.
- I can distinguish performance, load and stress investigations.
- I can explain why usability needs evidence from intended users.
- I can explain why regression checks are needed after changes.
- I can design closed box and open box checks.
- I can select boundary inputs and state expected outcomes.
- I can apply methods, record actual evidence and interpret mismatches.
- I can explain why methods overlap and why passing tests does not prove absence of all faults.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-2-1-testing-methods.md)

[Revisit Testing components](2-12-1-testing-components-learn.md) · [Revision reference: automation methods](../../ca102-intro-to-programming/2-12-testing/2-12-3-1-automation-methods.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.12.2 Testing methods, items 2.12.2.1–2.12.2.2, printed pp. 18–19, PDF pp. 27–28.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.12.2.1–2.12.2.2.

The specification establishes scope; the depth guide clarifies explanation and application. Scenarios, questions and test procedures are original teaching material, not official assessment questions. Proposed tests and expected results are not claims of execution against a booking service.
