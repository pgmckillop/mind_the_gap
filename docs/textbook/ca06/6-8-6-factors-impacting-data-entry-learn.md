---
title: 6.8.6 Factors impacting data entry
description: Explain the time needed to create screens, the expertise required to create them and the time needed to enter data.
---

# 6.8.6 Factors impacting data entry

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

!!! info "Learn and practise"
    Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Revisit [Methods to avoid data entry errors](6-8-5-methods-to-avoid-data-entry-errors-learn.md) for validation, double entry, drop-down menus and pre-filled boxes. Here, examine the resources needed to create and use entry screens.

## What you will learn

You will explain the three factors specified in **6.8.6**:

- Time needed to create the screens.
- Expertise needed to create screens.
- Time needed to enter the data.

You will distinguish development effort from repeated operational effort and explain why a screen must be planned, implemented and tested rather than judged by its appearance alone.

The broader judgement about factors and data quality belongs to **6.8.7**. This page establishes the factors and their effects.

## Start with a problem

A college needs a screen for recording equipment loans. A basic form can be produced quickly, but staff must type every identifier, check details manually and repeatedly correct confusing entries.

A more developed form could retrieve equipment details, offer suitable choices and give clear validation messages. Those features take time and expertise to implement and test, but may reduce work each time a loan is recorded.

The development task and the user's repeated entry task are different activities. Both need to be understood when planning an effective system.

## The three factors at a glance

| Factor | Main question | Effect |
|---|---|---|
| Screen creation time | How much time is needed to plan, implement and test the screen? | Affects delivery schedules and whether the required behaviour can be completed properly. |
| Screen creation expertise | What knowledge and practical skills are needed? | Affects whether controls, rules and connections work accurately and are usable. |
| Data entry time | How long does a user need to complete the entry task? | Affects throughput, waiting and recurring staff effort. |

A screen that is quick to build is not necessarily quick to use. A screen that looks simple can require careful work behind its controls.

## Time needed to create the screens

### Explanation

Screen creation includes understanding the task, choosing and arranging controls, implementing behaviour, connecting relevant data and testing the result.

| Activity | Why time is needed | Equipment-loan example |
|---|---|---|
| Establish requirements | Identify the correct fields, rules and user task. | Determine which item and borrower details must be recorded. |
| Design the layout | Arrange information and controls in a usable order. | Keep related identifiers and retrieved details together. |
| Implement controls and rules | Make the screen behave as specified. | Add quantity validation and a current equipment-category list. |
| Connect data | Retrieve, submit and save the intended values. | Ensure the selected item code is stored with the correct loan. |
| Test and revise | Check behaviour and observe relevant use. | Confirm error messages, keyboard movement and stored records. |

A developer should not estimate screen creation solely by counting text boxes. Two screens with the same number of fields can require different effort if one uses fixed inputs while the other retrieves changing information and applies several rules.

!!! example "Worked example — a pre-filled field needs more than a visible box"
    The form should retrieve a selected borrower's contact number automatically.

    Creation work includes locating the correct record, displaying its value, refreshing it when the borrower changes and handling missing information. The team must also establish whether the field is editable and what happens to an edited value.

    Testing must confirm that the previous borrower's number is not left on screen after selection changes. Producing the visible control alone does not complete the feature.

### What can increase creation time?

More complicated rules, changing requirements, unfamiliar components and several data connections can add development and testing work. Reviewing the screen with intended users may reveal improvements that need further time.

Reusing a suitable, tested component can reduce some work. It still needs checking against the new context; an existing control may use the wrong range, labels or data mapping.

!!! warning "Common mistake — reuse means no testing"
    A previously working drop-down can still store the wrong code in a different form. Reuse reduces some implementation work, not the need to establish correct behaviour in the new screen.

## Expertise needed to create screens

### Explanation

**Expertise** is the knowledge and practical ability required to design and implement the screen effectively. It includes understanding the data and task as well as operating the development tool.

| Area of expertise | Why it matters |
|---|---|
| Requirements and data meaning | Prevents the wrong field, rule or relationship being implemented. |
| Interface design | Helps users identify controls, understand labels and complete the task. |
| Programming and validation | Makes selections, messages and checks behave correctly. |
| Data integration | Ensures displayed and saved values correspond to the intended records. |
| Testing and diagnosis | Finds faults and establishes that corrections work. |

The skills can be shared across a team. One person need not perform every role, but the project needs access to the relevant knowledge and a way to resolve uncertainties.

!!! example "Worked example — a correct label with an incorrect value"
    A drop-down displays “Camera”, but its stored code identifies a tripod.

    The screen may look clear and allow quick selection, yet record the wrong item category. The developer needs to understand both the interface control and the relationship between labels and codes.

    A useful check compares the selected label, submitted value and saved record against the approved category reference.

### Expertise affects planning

A team unfamiliar with a tool may need learning time or support. A technically experienced developer may still need a user or subject specialist to explain the task accurately.

Do not assume that a skilled developer can produce any screen instantly. Expertise can improve the quality and efficiency of the work, but requirements, implementation and verification still take time.

!!! warning "Common mistake — technical skill alone supplies the business rule"
    Knowing how to write a range check does not establish the correct permitted quantity. The developer needs the actual requirement and someone able to resolve uncertainty about it.

## Time needed to enter the data

### Explanation

Data entry time includes more than typing characters. Users may need to find the source, identify a record, select choices, check supplied values, respond to validation and confirm the result.

| Part of the entry task | Possible effect on time |
|---|---|
| Finding and reading source information | Unclear sources or frequent switching can slow entry. |
| Understanding fields | Precise labels can reduce hesitation and requests for help. |
| Typing or selecting values | Suitable choices and known values can reduce repetitive typing. |
| Checking correctness | Review takes time but can prevent later correction work. |
| Correcting a rejected entry | Clear messages and retained acceptable fields can limit repeated effort. |
| Waiting for responses | Slow retrieval or saving can extend the task even when typing is quick. |

The relevant measure is the defined completed task. State whether a timing includes searching for the record, correction and saving; otherwise two estimates may not be comparable.

!!! example "Worked example — repeated time accumulates"
    A form takes an illustrative average of 45 seconds per completed record. Staff enter 400 records in a day.

    ```text
    400 × 45 seconds = 18,000 seconds = 5 staff-hours
    ```

    A revised form takes 30 seconds per record under comparable conditions:

    ```text
    400 × 30 seconds = 12,000 seconds
    12,000 seconds = 3 hours 20 minutes
    Difference = 6,000 seconds = 1 hour 40 minutes
    ```

    These are supplied teaching assumptions, not measurements of an actual college system. They show why a small per-record difference can matter when the task repeats many times.

    The difference represents entry-task time under those assumptions. It does not automatically become an equivalent reduction in staffing or establish the revised screen's accuracy.

## Connect creation effort to repeated use

### Explanation

A feature may require extra creation time but save time on many later entries. Conversely, an elaborate feature for a rare task may add more work than it avoids. Compare equivalent tasks and include the work needed to keep the feature usable.

!!! example "Worked example — estimate where entry-time savings match extra development"
    A revised screen requires **eight additional development hours**. It saves an assumed **15 seconds per completed record**, with all other relevant behaviour remaining suitable.

    ```text
    Eight hours = 28,800 seconds
    28,800 ÷ 15 = 1,920 records
    ```

    After 1,920 records, the accumulated entry-task saving equals eight hours. At 400 records per day, that is 4.8 working days of entry at the stated rate.

    This is a comparison of time quantities, not a financial return calculation. Developer and entry-staff time may have different costs. Training, maintenance, variation in task time and other work are excluded from this simplified example.

The calculation helps explain the relationship between initial and recurring effort. It does not replace checking whether the screen supports the intended users and records data correctly.

## Avoid misleading conclusions

| Claim | What needs qualification? |
|---|---|
| “Fewer fields always means faster entry.” | Required information cannot be omitted, and unclear combined fields can add work. |
| “A drop-down always saves time.” | A very long or poorly labelled list can be slow to search. |
| “Pre-filled values need no attention.” | They may be stale or unsuitable and still need review. |
| “Double entry is wasted time.” | Extra entry time may be justified for important details, although it should address a meaningful risk. |
| “The fastest user proves the form is efficient.” | Experience and task conditions vary; observe representative users and workloads. |

A usable design should help people complete the required task, not merely minimise visible actions. A form that submits quickly but creates repeated correction work may have a misleadingly short initial timing.

## Gather useful evidence

To explain these factors in a real development situation:

1. Identify the complete entry task and required outcomes.
2. Break screen creation into planning, implementation, connection and testing work.
3. Identify the expertise already available and any learning or specialist support needed.
4. Observe or estimate entry time using stated, comparable conditions.
5. Consider how often the task repeats and what ongoing maintenance is required.

Keep estimates distinct from observed timings. A calculated daily workload depends on the assumed per-record duration and volume; state both.

## Your turn

!!! question "Your turn — explain the factors"
    A college is replacing an equipment-loan form. It plans to add a category drop-down, retrieve borrower contact details and validate loan quantities. The form will be used 300 times per day.

    **A. Creation time:** identify four development activities that need time. Explain why implementing the visible controls is not enough.

    **B. Expertise:** identify three kinds of knowledge or skill needed, each connected to one planned feature.

    **C. Entry time:** the existing task takes an assumed 50 seconds per record and the revised task 35 seconds. Calculate each daily workload and the daily difference for 300 records.

    **D. Initial effort:** the revision takes ten additional development hours. Using the assumed 15-second saving, calculate the number of records needed for accumulated entry-time savings to equal those ten hours. State two limitations of that estimate.

    **E. Explain a risk:** a developer proposes removing all review and validation so the form submits faster. Explain why this does not establish a more effective entry process.

??? success "Check your answer — entry factors"
    **A. Creation activities:** establish fields and rules, design the layout, implement controls, connect borrower data and storage, and test and revise the workflow. Visible controls can still use incorrect mappings, stale information or faulty rules.

    **B. Expertise:** interface design supports clear category selection; data integration ensures the correct borrower's details appear; programming and requirement knowledge support the quantity rule; testing checks submitted and saved outcomes. Connect the chosen skill to what it enables.

    **C. Workloads:**

    ```text
    Existing: 300 × 50 = 15,000 seconds = 4 hours 10 minutes
    Revised: 300 × 35 = 10,500 seconds = 2 hours 55 minutes
    Difference: 4,500 seconds = 1 hour 15 minutes per day
    ```

    **D. Matching time quantities:** ten hours are 36,000 seconds. `36,000 ÷ 15 = 2,400` records, equivalent to eight days at 300 records per day. This excludes training and maintenance and assumes a consistent saving on equivalent completed tasks. It also compares time rather than monetary cost and does not establish accuracy.

    **E. Risk:** quicker submission may permit incorrect records and transfer work to later correction. Required outcomes and an appropriate definition of the complete task must be preserved before comparing speed. This aspect identifies the factors; a full quality-versus-method judgement is developed in 6.8.7.

## Check your understanding

1. What are the three specified factors impacting data entry?
2. Why can two screens with the same number of fields take different time to create?
3. Why does screen creation require knowledge of data meaning?
4. What can entry time include beyond typing?
5. Why does frequency of use matter when explaining a small time saving?
6. Why must an estimate state what is included and excluded?

??? success "Check your answer — understanding questions"
    1. Time to create screens, expertise to create screens, and time to enter data.
    2. Rules, connections, dynamic behaviour and testing needs can differ even when the visible field count is the same.
    3. A technically working control can use the wrong rule, identifier or relationship if the task is misunderstood.
    4. Reading sources, retrieving records, selecting options, reviewing, correcting errors and waiting for processing.
    5. A repeated saving accumulates across many records; a rare task offers fewer opportunities to recover extra creation effort.
    6. Different timing boundaries or omitted work can make comparisons misleading. Explicit assumptions show what the conclusion can support.

## Revision checklist

- I can name and explain all three specified factors.
- I can distinguish creation time from repeated entry time.
- I can explain why planning, implementation and testing all need time.
- I can connect technical and task knowledge to working entry features.
- I can explain how labels, choices, review and waiting affect entry time.
- I can calculate a workload from stated duration and volume assumptions.
- I can explain the limits of a simplified comparison of initial and recurring time.
- I can avoid equating faster submission with a correctly completed task.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg)](../../ca106-data/6-08-data-systems/6-8-0-data-systems.md)

[Revisit Methods to avoid data entry errors](6-8-5-methods-to-avoid-data-entry-errors-learn.md) · [Revision reference: factors and data-quality judgements](../../ca106-data/6-08-data-systems/6-8-7-entry-factors.md)

## Source basis

Pearson. (2025). *T Level Technical Qualification in Digital Software Development (Level 3)* (Version 1.0), 6.8.6, printed p. 34, PDF p. 43.

Pearson. (n.d.). *Guide to content depth: Core component*, guidance for 6.8.6.

The specification establishes the three factors; the depth guide clarifies planning, development, testing, expertise and operational entry time. Scenarios, questions and workload figures are original teaching material, not official assessment questions. All durations and savings are illustrative assumptions rather than measured project results.
