---
title: 2.12.1 Testing components
description: Explain why software, hardware, data and interfaces should be checked before integration, and why the resulting service still needs testing.
---

# 2.12.1 Testing components

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-1-1-testing-components.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    This page covers **2.12.1 Testing components**, including the detailed requirement numbered **2.12.1.1** in the specification. Testing methods are covered separately in the [testing methods revision reference](../../ca102-intro-to-programming/2-12-testing/2-12-2-1-testing-methods.md).

## What you will learn

You will explain why individual components should be tested before they are combined into a final solution. You will consider:

- Software.
- Hardware.
- Data.
- Interfaces.
- The resulting service or final product.

You will connect checks to expected results, use evidence to investigate faults, and explain why individually successful components do not guarantee a successful complete service.

## Start with a problem

An activity centre introduces a booking system. A customer selects three places costing £8 each. The system should calculate £24, save the booking and produce the correct attendance list.

The printed list shows two places and a total of £16. What failed?

The calculation could be wrong, but that is only one possibility. The interface might have sent the wrong quantity, the stored data might be incorrect, or the report might have read an older record. Connecting everything before checking any individual part makes the fault harder to locate.

## Why test components before combining them?

### Explanation

A **component** is a part of a solution with a defined role. **Integration** means connecting parts so that they work together.

Testing a component separately means giving it controlled conditions and comparing its actual behaviour with an expected result. Where necessary, other parts can be represented by controlled inputs or test substitutes. A substitute supplies predictable behaviour so that the component being investigated can be checked more directly.

| Reason                             | How separate checking helps                                                          | Example                                                                           |
| ---------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Locate faults                      | Fewer interacting parts reduce uncertainty about where a failure originates.         | Call the fee function directly before adding the booking screen.                  |
| Correct faults earlier             | A defect can be corrected before other parts depend on its incorrect behaviour.      | Correct the calculation before connecting payment processing.                     |
| Avoid misleading results           | A faulty dependency can otherwise make a correct component appear faulty.            | Verify the supplied quantity before blaming the reporting calculation.            |
| Check agreed expectations          | Each part can be checked against its required inputs, outputs and behaviour.         | Confirm that a booking request uses the agreed field names and value types.       |
| Improve reliability and quality    | Evidence from several levels helps reveal faults before users depend on the service. | Check calculation, storage and reporting before accepting a live booking.         |
| Use development effort efficiently | Controlled checks can reduce repeated investigation across the whole solution.       | Recheck a corrected function directly before repeating a longer booking workflow. |

Testing requires effort itself. Its benefit is better evidence and earlier detection, not a guarantee that every fault will be found or that every project will take less time.

!!! warning "Common mistake — a passed test proves the component is fault-free"
A pass shows that the observed result met the expectation **under the conditions tested**. Untested inputs, environments and interactions may still reveal faults.

## Software

### Explanation

Software checks investigate whether code performs its required role. Relevant behaviour includes calculations, validation, decisions, repeated processing and error handling.

A controlled check supplies known input and states the expected result before execution. This provides a basis for deciding whether the observed behaviour is correct.

!!! example "Worked example — a fee calculation"
The centre charges £8 per place. For three places, the expected fee is:

    ```text
    3 × £8 = £24
    ```

    Call the fee function with quantity `3` and price `8`. Compare the returned value with `24`.

    - A returned value of `24` supports confidence in this calculation for these inputs.
    - A returned value of `16` reveals a mismatch that can be investigated before connecting the screen or database.
    - A correct return value does not establish that the screen sends the correct quantity or displays the returned fee correctly.

    Other checks would be needed for the function's remaining requirements, including its specified response to unacceptable inputs.

## Hardware

### Explanation

Hardware checks establish whether physical devices and their relevant connections operate as required in the intended environment. Examples include a printer, scanner, workstation or network connection used by the solution.

Testing hardware helps distinguish a physical or connection problem from a software defect. A working device on one workstation does not establish that the intended deployment can use it correctly.

!!! example "Worked example — checking the attendance printer"
Before connecting the reporting workflow, send a known test document from the intended workstation to the selected printer.

    Check that the job reaches the correct device and that the output is readable and complete. Record the device and relevant conditions.

    If the test document does not print, investigate the device, connection and configuration before blaming the attendance-report calculation. If it prints correctly, the report workflow still needs its own checks: the correct booking records might not reach that printer.

## Data

### Explanation

Data is an input to the solution and an output of its processing. Correct code cannot produce a dependable service if the records it receives are missing, unsuitable or incorrectly represented.

Checks can examine whether required fields are present, values have appropriate types and ranges, identifiers are retained, and stored information can be retrieved without unintended changes.

!!! example "Worked example — preserving a participant identifier"
A test participant has identifier `"00127"`. In this solution, the identifier is defined as text, and its leading zeros must be preserved.

    Save a representative record, retrieve it and compare the identifier with the expected value `"00127"`.

    If the retrieved identifier is `"127"`, the representation has changed. Investigate where the text was converted or altered before connecting further processing that relies on exact identifiers.

    A correctly preserved identifier does not prove that every field or record is correct. Checks must also cover the other relevant data requirements.

!!! warning "Common mistake — acceptable format guarantees factual accuracy"
A correctly formatted date can still be the wrong appointment date. Data checks need to reflect the requirements; a type or format check alone cannot establish that every value is factually correct.

## Interfaces

### Explanation

An **interface** is a boundary through which parts of a solution exchange information. It can include a user interface, but it is not limited to the visible screen. A function call, a request to another service and a database connection also involve agreed ways of exchanging information.

Check that the two sides agree about field names, types, formats, required values, returned results and error responses. Individually working components can still disagree at their boundary.

!!! example "Worked example — a mismatched quantity field"
A booking service expects the field name `quantity`. The screen instead sends `places`.

    ```json
    {
      "session_id": "S104",
      "places": 3
    }
    ```

    The screen may appear to collect three places correctly, and the fee function may correctly calculate a fee when called directly. The request still fails the agreed interface because the service does not receive `quantity`.

    Compare the submitted request with the agreed format. Correct the field mapping and repeat the check with the expected request:

    ```json
    {
      "session_id": "S104",
      "quantity": 3
    }
    ```

    Also check the specified response when a required field is missing. The service should return the agreed validation response rather than silently creating an incorrect booking.

Testing an interface against a controlled counterpart can establish useful evidence before full integration. It must later be checked with the real connected components as well.

## The resulting service: the final product

### Explanation

The final service is the complete outcome delivered to the user. It combines software, hardware, data and interfaces. It therefore needs checks that follow a meaningful user task through the connected solution.

Component checks take place before and during integration. A complete-service check takes place once the relevant parts are connected. The specification lists the resulting service alongside the other targets; this does not mean the complete final product can be checked in isolation before it has been assembled.

!!! example "Worked example — a complete booking outcome"
Use a controlled test session with sufficient capacity. Book three places at £8 each.

    | Stage | Expected evidence |
    |---|---|
    | Enter the request | The selected session and quantity `3` are submitted correctly. |
    | Calculate the fee | The fee is £24. |
    | Save the booking | One booking is stored with the correct session, quantity and fee. |
    | Confirm the result | The displayed confirmation agrees with the stored booking. |
    | Produce the attendance list | The correct session list includes the booking once and records three places. |
    | Print the output | The intended printer produces a complete, readable list. |

    Check relevant failure behaviour too. For example, if saving fails, the service should not claim that the booking has been confirmed. Use the specified expected response as the basis for the check.

    This complete workflow can reveal problems that successful individual checks did not expose, such as an incorrect field mapping or a report retrieving the wrong session.

!!! warning "Common mistake — all components passed, so the service must work"
Components can work independently but fail when connected. Check the exchanges between them and the complete user outcome, including relevant failure and recovery behaviour.

## Use evidence to investigate a failure

### Explanation

Separate checks provide reference points when a connected result is wrong. They help narrow the investigation rather than prove in advance which part is responsible.

!!! example "Worked example — £24 becomes £16"
The function returns £24 when called directly with quantity `3` and price `8`. The attendance list nevertheless shows two places and £16.

    | Evidence to inspect | Question it helps answer |
    |---|---|
    | Submitted request | Did the interface send quantity `3`? |
    | Values received by the calculation | Did the connected workflow actually call it with quantity `3`? |
    | Saved booking | Was the correct quantity and fee stored? |
    | Report query and selected record | Did the report retrieve the intended booking and session? |
    | Displayed or printed fields | Were the retrieved values mapped correctly into the output? |

    Do not assume that the calculation is definitely correct in every situation because one direct check passed. Use the known result to guide further checks of the failing workflow and its actual inputs.

After correcting a fault, repeat the check that revealed it. Then repeat relevant connected checks to establish whether the correction resolved the service problem and affected other behaviour.

## A practical sequence

1. Establish each component's role and expected behaviour.
2. Prepare controlled inputs and state expected results.
3. Check the individual parts and record actual evidence.
4. Investigate mismatches, correct faults and retest.
5. Connect parts and check the information exchanged between them.
6. Check the complete service against the required user outcomes.
7. Repeat relevant checks as the solution changes.

This is a useful progression, not a claim that development happens only once in a fixed line. Components and connections may need repeated checking throughout development.

## Your turn

!!! question "Your turn — plan and interpret component checks"
A college equipment-loan service uses a barcode scanner, a loan application, stored equipment records and a receipt printer. A successful loan must associate the correct item with the correct student and issue one accurate receipt.

    **A. Choose checks**

    Propose one check for each target: software, hardware, data, interfaces and the resulting service. State an expected result for each. Explain how checking the individual parts first would help.

    **B. Investigate a failure**

    A scanner correctly reads the test barcode when checked separately. In the connected service, the wrong equipment description appears. Identify three places to inspect before concluding that the scanner is faulty.

    **C. Evaluate a claim**

    A developer says: “Every function passed a test, so we can release the complete service without further testing.” Explain why this conclusion is not justified.

??? success "Check your answer — component checks"
**A. Possible checks**

    | Target | Check | Expected result |
    |---|---|---|
    | Software | Call the loan function with known permitted inputs. | It creates the required loan result for the specified item and student. |
    | Hardware | Scan a known test barcode; check the receipt printer with known output. | The scanner returns the expected code; the selected printer produces readable output. |
    | Data | Store and retrieve a representative equipment record. | Its identifier and description remain correct and complete. |
    | Interfaces | Compare the submitted item and student fields with the agreed request format. | Correct field names and values reach the loan component; missing required fields receive the specified response. |
    | Resulting service | Complete one permitted equipment loan through the connected workflow. | One correct loan is saved and one accurate receipt is issued. |

    Separate checks reduce uncertainty about the origin of a fault and allow corrections before other parts depend on incorrect behaviour. These example checks would form part of a wider set based on the requirements.

    **B. Possible investigation points**

    Inspect the value submitted by the interface, the lookup used to retrieve the equipment record, and the stored association between barcode and description. Also check which returned field is displayed. A successful separate scan provides useful evidence but does not rule out every scanner or connection problem under different conditions.

    **C. Evaluating the claim**

    The tests establish evidence only for the tested functions and conditions. Hardware, data, interfaces and connected workflows may still fail. Check integration and complete-service outcomes before concluding that the required behaviour has been demonstrated.

## Check your understanding

1. Why does testing a component separately help locate faults?
2. Give one reason for checking hardware before relying on the complete workflow.
3. Why can correct software still produce an incorrect outcome when supplied with unsuitable data?
4. What can an interface check reveal that a direct calculation check cannot?
5. Why must the resulting service be checked even after individual components pass?
6. What should happen after a fault is corrected?

??? success "Check your answer — understanding questions" 1. Controlled conditions and fewer interacting parts reduce the possible sources of a mismatch. 2. It can reveal a device, connection or configuration problem before that failure is mistaken for a software defect. 3. The software may correctly process values that are missing, incorrect or unsuitable for the intended task. The input still needs to meet its requirements. 4. Mismatched field names, types, formats or error responses between connected parts; for example, `places` being sent where `quantity` is required. 5. Interactions and complete user outcomes are not established by isolated results. Correct parts can exchange incorrect information or be connected incorrectly. 6. Repeat the failed check and relevant connected checks, recording whether the expected behaviour is now observed and whether other behaviour has been affected.

## Revision checklist

- I can explain why components should be tested before integration.
- I can distinguish software, hardware, data and interface checks.
- I can describe a complete-service check in terms of a user outcome.
- I can state an expected result and compare it with actual evidence.
- I can explain how separate checks help investigate faults.
- I can explain why one passed test does not prove an absence of defects.
- I can explain why integration and complete-service checks remain necessary.
- I can describe correction and retesting as a repeated process.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-12-testing/2-12-1-1-testing-components.md)

[Revision reference: testing methods](../../ca102-intro-to-programming/2-12-testing/2-12-2-1-testing-methods.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), item 2.12.1.1 within 2.12.1 Testing components, printed p. 18, PDF p. 27.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.12.1.1.

The specification establishes the scope; the depth guide clarifies the reasons for checking individual components before integration. Scenarios, examples and questions are original teaching material, not official assessment questions.
