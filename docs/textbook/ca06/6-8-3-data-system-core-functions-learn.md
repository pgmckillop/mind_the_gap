---
title: 6.8.3 Data system core functions
description: Explain the purposes of input, search, save, integrate, organise (index), output and the feedback loop in a data system.
---

# 6.8.3 Data system core functions

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Data wrangling](6-8-1-data-wrangling-learn.md) and [Data wrangling steps](6-8-2-data-wrangling-steps-learn.md) for preparing source data before use. This page examines the core functions of the wider data system.

## What you will learn

You will explain the purpose of each function specified in **6.8.3**:

- Input.
- Search.
- Save.
- Integrate.
- Organise (index).
- Output.
- Feedback loop.

You will distinguish related functions and explain how they support a complete service. These functions are not a compulsory sequence that every request follows exactly once.

## Start with a problem

A receptionist enters a booking, retrieves an existing participant, saves the reservation and prints a session list. The organisation also combines bookings from its website and reception desk.

Later, staff report that searching is slow and customers repeatedly enter dates incorrectly. A useful data system must do more than accept and display values: it must retain information, retrieve it, bring sources together, support access and use evidence to improve its operation.

## What is a data system?

### Explanation

A **data system** brings together people, procedures, software, hardware and stored data to support the collection and use of information. Its core functions describe what it does with data, rather than a list of individual products to purchase.

| Function | Main purpose | Example in a booking service |
|---|---|---|
| Input | Allow data to enter the system. | Receive a booking form or scanner reading. |
| Search | Find and retrieve specified data. | Find a participant by identifier. |
| Save | Retain data for later use in controlled storage. | Store a confirmed booking. |
| Integrate | Combine data from sources so it can be used together. | Bring website and reception bookings into a common view. |
| Organise (index) | Arrange data and access structures to support efficient retrieval. | Maintain an index for booking-identifier lookups. |
| Output | Present or deliver results for use. | Display confirmation or produce an attendance list. |
| Feedback loop | Use evidence about operation and outcomes to guide improvement. | Review repeated entry errors, improve the form and check the effect. |

## Input

### Explanation

**Input** allows data to enter a system. It can come from a person, a device, a file or another software service. A keyboard form is one input route, not the definition of input itself.

| Source | Example | Consideration |
|---|---|---|
| Person | A receptionist enters a participant identifier. | Field meaning and permitted values must be clear. |
| Device | A scanner supplies an equipment code. | The code must reach the intended field in a usable representation. |
| File | A supplier sends a booking export. | Structure and format must match the import agreement. |
| Another service | A website submits a booking request. | Fields and responses must be understood by both sides. |

!!! example "Worked example — receive a booking request"
    A form sends participant `P127`, session `S104` and quantity `3`. These values enter the booking system as input.

    Checks may establish that required fields are present and the quantity meets the rule. Receiving data does not automatically mean it is valid, factually correct or permanently saved.

    If the form shows the entered values but the user closes it before saving, the system may not retain a booking. Input and saving are distinct functions.

## Search

### Explanation

**Search** finds data matching specified criteria and makes the relevant result available. The criterion might be an exact identifier, a date range or a combination of fields.

The result may contain one record, several records or no records. The interface should represent these outcomes appropriately rather than confuse “no match” with a system failure.

!!! example "Worked example — select the correct records"
    | Booking | Session | Status |
    |---|---|---|
    | B501 | S104 | Confirmed |
    | B502 | S205 | Confirmed |
    | B503 | S104 | Cancelled |

    A search for **confirmed bookings in S104** should retrieve B501. Searching only by session would also retrieve B503, which does not meet the complete criterion.

    Correct retrieval depends on the meaning and combination of the conditions, not merely on the presence of a search box.

Searching does not necessarily change the records. It locates information that may then be displayed, used in a calculation or passed to another function.

## Save

### Explanation

**Save** retains data so that it can be used later. It may create a new record or update an existing one in a file, database or other persistent storage.

Saving must support the system's security and integrity requirements. Storage does not become secure merely because a Save button was pressed: appropriate access controls and other protections need implementation.

!!! example "Worked example — preserve a booking"
    After the booking is accepted, the system stores its identifier, participant, session, quantity and status together. The saved record can be retrieved after the entry screen is closed.

    A success message should reflect the actual saving outcome. If saving fails, displaying “Booking saved” would mislead the user. If the outcome is uncertain after a lost response, checking status before resubmission can help avoid duplicates.

Saving is also different from making a recovery copy. Saving the current record does not by itself establish that an earlier version can be restored after damage or loss.

!!! warning "Common mistake — visible means saved"
    A value displayed in a form may exist only in the current working state. Check the required persistence rather than assuming that appearance on screen proves storage.

## Integrate

### Explanation

**Integration** combines data from different sources so it can be used together. It requires agreement about what fields, identifiers, units and codes mean—not just copying files into one folder.

!!! example "Worked example — bring bookings together"
    Reception and the website both supply bookings. Their fields differ:

    | Reception field | Website field | Shared meaning |
    |---|---|---|
    | participant_id | customer_ref | Participant identifier |
    | session_code | activity_session | Session identifier |
    | places | quantity | Number of booked places |

    Map equivalent fields to a shared representation. Confirm that identifiers refer to the same participant and session systems, and reconcile records that represent the same booking.

    Simply appending both sources could duplicate a booking already synchronised between them. Conversely, treating every identical quantity and session as a duplicate could remove separate legitimate bookings.

Data wrangling can support integration by preparing compatible representations and investigating quality problems. Integration describes bringing sources together for use; wrangling describes preparation work that may be needed before or during that process.

## Organise (index)

### Explanation

**Organising** arranges data for usable access. **Indexing** creates or maintains an access structure that helps locate records using selected values.

An index is comparable to a book index: it helps locate relevant content without reading every page. In a data system, it can associate search-key values with locations or references to the corresponding records.

!!! example "Worked example — support identifier lookup"
    A system holds many booking records and frequently retrieves one by booking identifier. An index on that identifier can help locate the relevant record without a full scan of every booking for a typical lookup.

    The index must remain consistent as bookings are added, changed or removed. It occupies storage and can add update work. Therefore, indexing every field indiscriminately is not automatically a good design.

An index does not necessarily rearrange the underlying records or guarantee the order of a displayed result. If a report must be ordered by session time, specify and produce that output order explicitly.

!!! warning "Common mistake — search and index mean the same thing"
    Search is the retrieval task. An index is one structure that may support that task efficiently. A system can search without an index, and an index still needs a search request to identify the required result.

## Output

### Explanation

**Output** presents or delivers data and processing results for use. It can be a screen, a printed document, a file or a response to another software component.

The form and content should suit the recipient and task. A receptionist's session list and another service's structured response may use the same underlying bookings but different representations.

!!! example "Worked example — produce an attendance list"
    After retrieving confirmed bookings for S104, the system outputs the participant identifiers and booked quantities needed by staff. Cancelled bookings are excluded by the stated report rule.

    A useful output identifies the selected session and relevant date so staff can interpret it. A well-formatted list for the wrong session is still unsuitable.

    Saving that report file is a storage action; delivering or presenting its contents is an output action. One operation can support more than one function.

An output should distinguish unknown or incomplete information from confirmed values. For example, an empty result can mean that no records match the selected criteria; a failed retrieval should not silently appear as a genuine zero-attendance report.

## Feedback loop

### Explanation

A **feedback loop** uses evidence from the system's operation or results to guide a change, then checks the effect. It supports continuing improvement rather than treating the first implementation as final.

Evidence may come from users, error records, performance measurements or checks comparing outputs with intended outcomes.

| Part of the loop | Example |
|---|---|
| Observe | Review repeated rejected date entries and staff reports of confusion. |
| Interpret | Establish that users cannot tell which date format is expected. |
| Change | Improve the date-entry control and explanatory label. |
| Check the effect | Compare appropriate subsequent evidence and observe whether users complete the task more successfully. |
| Continue | Retain, refine or reconsider the change according to its outcomes. |

!!! example "Worked example — use feedback rather than merely collect it"
    Staff report that the participant search returns too many similar names. Investigation shows that exact identifier lookup is available but difficult to find.

    The team improves the search interface, checks that results remain correct and observes whether staff can retrieve the intended participant more readily. The evidence has influenced the system and the change has been evaluated.

    Storing complaints in a folder without reviewing or acting on them would collect feedback but would not complete an improvement loop.

A feedback loop is not simply displaying “Saved” after a button click. That message is immediate user feedback and output. The core function discussed here uses operational evidence to guide and evaluate improvement.

## See the functions working together

!!! example "Worked example — an activity-centre workflow"
    1. **Input:** receive a request for participant P127 to book three places in S104.
    2. **Search:** retrieve the relevant session and participant information.
    3. **Save:** retain the accepted booking according to the system's rules.
    4. **Output:** show an accurate confirmation and later produce the session list.

    Meanwhile, **integration** brings website and reception records together, and **organisation/indexing** supports appropriate retrieval. A **feedback loop** uses evidence of errors, delays and user difficulties to improve the service.

    Not every function is a separate button or a stage repeated for every booking. For example, an index may already exist and be maintained as records change; feedback review may occur periodically.

## Your turn

!!! question "Your turn — identify purposes and connections"
    A college equipment-loan system receives scanned item codes, finds equipment details, records loans and issues receipts. It imports equipment records from two departments. Staff report slow identifier searches and confusing messages when an item is unavailable.

    **A. Identify:** give one example of each of the seven core functions in this scenario. Explain its purpose rather than merely repeat its name.

    **B. Distinguish:** explain why scanning an item does not prove that a loan has been saved, and why adding an index is not the same as issuing a search.

    **C. Integrate:** the departments use different equipment-code fields and date representations. Explain what must be established before combining the records.

    **D. Complete a feedback loop:** propose how evidence about slow search and confusing messages could lead to improvements, and how their effects would be checked.

??? success "Check your answer — core functions"
    **A. Possible examples:**

    | Function | Example and purpose |
    |---|---|
    | Input | A scanner supplies the item code so the system can process the requested item. |
    | Search | Retrieve equipment information matching that code. |
    | Save | Store the loan's item, borrower and required dates for later retrieval. |
    | Integrate | Bring both departments' equipment records into a compatible shared view. |
    | Organise (index) | Maintain suitable identifier access structures to support frequent retrieval. |
    | Output | Present equipment availability or issue an accurate receipt. |
    | Feedback loop | Use observed difficulties to change the system and evaluate the result. |

    **B. Distinctions:** scanning supplies input; persistence requires the loan record to be saved successfully. An index is a supporting organisation of values and record references; a search specifies which records are wanted and retrieves the result.

    **C. Integration:** establish field meanings, identifier relationships and documented date formats. Apply appropriate mappings and investigate collisions or suspected duplicates. Identical-looking codes do not necessarily identify the same item across separate departments.

    **D. Improvement:** measure representative search response times and observe staff using the messages. Investigate causes before changing the retrieval arrangement or interface. Check correct retrieval and relevant timings after a change, and observe whether users understand the revised unavailable-item message. Merely counting complaints does not establish that an improvement worked.

## Check your understanding

1. What is the purpose of each of the seven core functions?
2. How do input and save differ?
3. Why is integration more than placing files in the same location?
4. What benefit can indexing provide, and what costs can it introduce?
5. Why must output suit its recipient and task?
6. What makes feedback into an improvement loop?

??? success "Check your answer — understanding questions"
    1. Input receives data; search retrieves specified data; save retains it; integrate combines sources; organise/index supports access; output presents or delivers results; the feedback loop uses evidence to guide and evaluate improvements.
    2. Data can enter the working system without being retained persistently. Saving establishes the required stored record.
    3. Sources need compatible meanings, identifiers and representations so the combined information can be used correctly.
    4. It can reduce retrieval work for appropriate searches, but needs storage and maintenance as records change.
    5. A result must provide the right information in a usable representation; technically produced output can still be irrelevant or misleading.
    6. Evidence is interpreted, informs an action and is followed by checking the effect, rather than simply being collected.

## Revision checklist

- I can name and explain all seven specified core functions.
- I can distinguish receiving input from saving a record.
- I can explain search criteria and possible result outcomes.
- I can explain how integration depends on shared meaning and appropriate mappings.
- I can distinguish search from organisation/indexing.
- I can explain why indexes have storage and update costs.
- I can identify outputs for people and other software.
- I can describe a feedback loop that checks whether an improvement worked.
- I can explain how functions cooperate without treating them as a fixed seven-stage sequence.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

[Revisit Data wrangling steps](6-8-2-data-wrangling-steps-learn.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.8.3, printed p. 34, PDF p. 43.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.8.3.

The specification establishes the seven functions; the depth guide clarifies their purposes, including feedback loops supporting improvement. Scenarios, records and questions are original teaching material, not official assessment questions.
