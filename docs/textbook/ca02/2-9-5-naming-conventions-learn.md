---
title: 2.9.5 Naming conventions
description: Choose meaningful identifiers and recognise and apply camelCase and snake_case consistently.
---

# 2.9.5 Naming conventions

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-5-conventions.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**.

    Focus on both the meaning of a name and the convention used to write it. A correctly styled name can still communicate very little.

## What you will learn

This page covers the three elements of **2.9.5 Naming conventions**:

- Meaningful names.
- camelCase.
- snake_case.

You will explain their purpose, recognise each style and choose names that communicate the role of variables and other identifiers. The wider effects of code style on readability are developed in the [2.9.6 revision reference](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-6-readability.md).

## Start with a problem

A booking program contains:

```python
x = 3
y = 8
z = x * y
```

It calculates `24`, but what do the values mean? Are they places and a price, hours and a rate, or something else?

Compare:

```python
places_requested = 3
price_per_place = 8
booking_fee = places_requested * price_per_place
```

The calculation is unchanged. The names explain its purpose and make it easier to check against the booking requirement.

## What is a naming convention?

### Explanation

A **naming convention** is an agreed way of choosing and writing identifiers. An **identifier** is a name used for an element of a program, such as a variable or function.

Conventions help developers recognise words, interpret roles and use names consistently. They reduce the effort needed to understand unfamiliar code and to work on it with others.

| Consideration | Question                                             | Example                                                                   |
| ------------- | ---------------------------------------------------- | ------------------------------------------------------------------------- |
| Meaning       | Does the name explain what the value represents?     | `booking_fee` communicates more than `x`.                                 |
| Word style    | Are word boundaries marked consistently?             | `bookingFee` or `booking_fee`.                                            |
| Context       | Is the name precise enough for its scope?            | `places_remaining` distinguishes capacity from a requested quantity.      |
| Agreement     | Does it follow the project's established convention? | A project using snake_case should not introduce `bookingFee` arbitrarily. |

A convention differs from a language rule. Python rejects an identifier containing a hyphen as a single variable name, but permits both `bookingFee` and `booking_fee`. A team can still require one of the permitted styles for consistency.

!!! warning "Common mistake — a permitted name is automatically a good name"
Python permits `x` as an identifier. That does not establish that it adequately describes a booking fee. Valid syntax, meaningful naming and consistent style are separate considerations.

## Meaningful names

### Explanation

A meaningful name communicates a value's purpose in its context. Prefer enough detail to distinguish related quantities without adding words that contribute little.

| Weak or ambiguous name | More informative choice | Reason                                                            |
| ---------------------- | ----------------------- | ----------------------------------------------------------------- |
| `n`                    | `places_requested`      | Identifies the quantity being requested.                          |
| `amount`               | `refund_amount_pence`   | Identifies the amount's role and unit.                            |
| `list1`                | `confirmed_bookings`    | Explains what the collection contains.                            |
| `flag`                 | `booking_confirmed`     | Communicates what a true/false value represents.                  |
| `date`                 | `session_date`          | Distinguishes it from booking or payment dates.                   |
| `value2`               | `places_remaining`      | Describes the current state rather than its position in the code. |

These are context-dependent improvements. A short name such as `x` can be meaningful for a mathematical coordinate. A long name is not automatically better than a short one.

### Distinguish values that are easily confused

A process may contain a requested quantity, a maximum capacity and a remaining capacity. Calling all three `number` makes it harder to see whether the correct value is used.

!!! example "Worked example — express a capacity decision"

````python
places_requested = 3
places_remaining = 5

    if places_requested <= places_remaining:
        places_remaining -= places_requested
    ```

    The names explain the comparison and update. After the accepted request, `places_remaining` is `2`.

    A name such as `maximum_capacity` would be misleading for this changing value if it means the session's fixed overall capacity. Choose a name that describes what the variable actually holds.

### Include units when they resolve ambiguity

`duration_minutes` distinguishes minutes from seconds. `price_pence` distinguishes integer pence from pounds. This can help prevent comparisons or calculations using incompatible units.

A name does not enforce the unit. The developer must still store and process the correct value.

!!! warning "Common mistake — a descriptive name guarantees correct behaviour"
Assigning a refund amount to `booking_fee` does not make it a fee. Check that the name, assigned value and later use all agree.

## camelCase

### Explanation

In **camelCase**, the first word begins with a lowercase letter and each later word begins with an uppercase letter. Words are joined without spaces or underscores.

| Words                  | camelCase               |
| ---------------------- | ----------------------- |
| booking fee            | `bookingFee`            |
| places remaining       | `placesRemaining`       |
| participant identifier | `participantIdentifier` |
| calculate total fee    | `calculateTotalFee`     |

The internal capitals mark word boundaries. `BookingFee`, with an initial capital, is a different convention commonly called PascalCase; it is not the lowercase-first camelCase used here.

!!! example "Worked example — apply camelCase consistently"
`python
    placesRequested = 3
    pricePerPlace = 8
    bookingFee = placesRequested * pricePerPlace
    print(bookingFee)
    `

    Output: `24`.

    This is valid Python. It illustrates camelCase rather than asserting that it is the preferred convention for ordinary Python variables.

## snake_case

### Explanation

In **snake_case**, words are usually lowercase and separated with underscores.

| Words                  | snake_case               |
| ---------------------- | ------------------------ |
| booking fee            | `booking_fee`            |
| places remaining       | `places_remaining`       |
| participant identifier | `participant_identifier` |
| calculate total fee    | `calculate_total_fee`    |

An underscore is part of the identifier. It is not a space or a minus sign.

!!! example "Worked example — apply snake_case consistently"
`python
    places_requested = 3
    price_per_place = 8
    booking_fee = places_requested * price_per_place
    print(booking_fee)
    `

    Output: `24`.

    This follows the conventional lowercase-with-underscores style used for ordinary Python variables and functions. Naming style does not change the multiplication.

## When should each convention be used?

### Explanation

Follow the convention established for the language, project and kind of identifier. A project's instructions can specify which permitted style to use. Existing interfaces may also supply names that must be used exactly.

| Situation                                                                    | Appropriate decision                                                                |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| A task explicitly requires camelCase                                         | Use names such as `placesRemaining` consistently.                                   |
| A task explicitly requires snake_case                                        | Use names such as `places_remaining` consistently.                                  |
| Ordinary Python variables and functions with no contrary project instruction | Use the established lowercase-with-underscores convention.                          |
| Maintaining a project with an agreed style                                   | Follow its convention and avoid unnecessary inconsistency.                          |
| Calling an existing function or reading an agreed field                      | Use its actual identifier exactly; personal preference cannot rename the interface. |

The specification requires understanding both conventions. Do not infer that one style is always correct in every programming language or for every kind of identifier.

A project may legitimately use different styles for different roles, such as classes and functions. That is a defined convention, rather than arbitrary mixing within the same category.

## Consistency and precise references

Python names are case-sensitive. `booking_fee`, `Booking_fee` and `bookingFee` are distinct names.

!!! example "Worked example — an inconsistent reference"
`python
    booking_fee = 24
    print(bookingFee)
    `

    In a fresh execution environment, this raises `NameError` because `bookingFee` has not been defined. The assignment established `booking_fee`.

    Correct the reference to `print(booking_fee)`. If changing the naming convention intentionally, update the definition and every relevant use consistently.

If both names already exist, inconsistency might produce a wrong value rather than an exception. This is another reason to use precise names and check all references.

!!! note "Rename with the whole context in view"
When renaming an identifier, check its definition, uses, tests and any external interface expectations. An editor's rename facility can help, but the developer must still review the result. Changing a local variable is different from changing a field name another component expects.

## Meaning and style work together

!!! example "Worked example — improve a small function"
Original code:

    ```python
    def calc(a, b):
        c = a * b
        return c
    ```

    Context: `a` is a requested number of places, `b` is the price per place in pence, and the returned value is the booking fee in pence.

    A meaningful snake_case version is:

    ```python
    def calculate_booking_fee(places_requested, price_per_place_pence):
        booking_fee_pence = places_requested * price_per_place_pence
        return booking_fee_pence
    ```

    Calling `calculate_booking_fee(3, 800)` returns `2400`, representing £24.

    A camelCase equivalent could use `calculateBookingFee`, `placesRequested`, `pricePerPlacePence` and `bookingFeePence` if the project required that convention.

    Simply changing `calc` to `calculateSomething` would improve word separation without explaining the purpose sufficiently. Both meaning and style need attention.

## Choose names systematically

1. Identify what the value or operation represents.
2. Distinguish it from related values, such as requested and remaining quantities.
3. Include a unit or other qualifier where ambiguity matters.
4. Apply the required word style consistently.
5. Check that every reference uses the exact identifier.
6. Review the name in its actual code context.

Avoid unnecessary abbreviations that readers must guess. A familiar project abbreviation may be appropriate, but an unexplained name such as `prq` is less recognisable than `places_requested`.

## Your turn

!!! question "Your turn — choose and apply names"
**A. Recognise the convention**

    Classify `bookingTotal`, `booking_total`, `BookingTotal` and `bookingtotal`. Which clearly follow the two conventions required here? Which makes multiple words harder to recognise?

    **B. Convert names**

    Write both camelCase and snake_case forms for:

    - places remaining
    - session start time
    - refund amount pence
    - calculate booking fee

    **C. Improve meaning**

    A program uses `x` for the number of requested places, `y` for their price in pence and `z` for the total fee. Rewrite the assignments and calculation using meaningful snake_case names. Use three places at 800 pence each.

    **D. Find a reference fault**

    Explain the problem in this fresh program and correct it:

    ```python
    places_remaining = 5
    placesRemaining = places_remaining - 2
    print(places_remaining)
    ```

    The intended output is the updated remaining capacity, `3`.

    **E. Make a judgement**

    A learner says: “camelCase is invalid Python, and longer names are always more meaningful.” Evaluate both claims.

??? success "Check your answer — naming activities"
**A. Recognition:** `bookingTotal` follows camelCase, and `booking_total` follows snake_case. `BookingTotal` uses an initial capital and is PascalCase rather than the camelCase defined here. `bookingtotal` does not visibly separate the two words and is harder to recognise at a glance.

    **B. Conversions:**

    | Words | camelCase | snake_case |
    |---|---|---|
    | places remaining | `placesRemaining` | `places_remaining` |
    | session start time | `sessionStartTime` | `session_start_time` |
    | refund amount pence | `refundAmountPence` | `refund_amount_pence` |
    | calculate booking fee | `calculateBookingFee` | `calculate_booking_fee` |

    **C. Meaningful calculation:**

    ```python
    places_requested = 3
    price_per_place_pence = 800
    booking_fee_pence = places_requested * price_per_place_pence
    ```

    The fee is `2400` pence. Names explain the quantity, rate and result, including the currency unit.

    **D. Reference fault:** the program creates a second variable instead of updating the original. It prints `5`. Use `places_remaining = places_remaining - 2`, then print `places_remaining` to produce `3`.

    **E. Judgement:** camelCase identifiers such as `bookingFee` are valid Python, although snake_case is the usual convention for ordinary variables and functions. Length alone does not ensure meaning: a concise, precise name can be clearer than a lengthy vague one. Follow project conventions and describe the actual role.

## Check your understanding

1. What is the purpose of a naming convention?
2. How does camelCase mark word boundaries?
3. How does snake_case mark word boundaries?
4. Why is `places_remaining` more useful than `number` in a capacity calculation?
5. Why might a unit belong in a name?
6. Why must all relevant references be checked when a name is changed?

??? success "Check your answer — understanding questions" 1. It establishes a consistent approach to writing and choosing identifiers, helping readers recognise and interpret them. 2. The first word starts lowercase, and subsequent words start uppercase, without separators. 3. Lowercase words are separated by underscores. 4. It identifies the specific quantity and distinguishes it from requested places or maximum capacity. 5. It can prevent ambiguity between values such as pence and pounds or minutes and seconds, although the stored value must still match the name. 6. Inconsistent references may raise an error, use a different variable or break an agreed interface.

## Revision checklist

- I can explain the purpose of naming conventions.
- I can choose names that describe a value's actual role.
- I can distinguish meaningful naming from valid identifier syntax.
- I can recognise and apply camelCase and snake_case.
- I can distinguish camelCase from an initial-capital style.
- I can follow a stated project convention consistently.
- I can explain why names, values and units must agree.
- I can identify incorrect or inconsistent references.
- I can improve names without changing the intended calculation.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-5-conventions.md)

[Revisit Order of actions](2-9-4-order-of-actions-learn.md) · [Revision reference: code readability](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-6-readability.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.9.5, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.9.5.

The specification establishes scope: meaningful names, camelCase and snake_case and their purpose. Examples, scenarios and questions are original teaching material, not official assessment questions. Python examples distinguish language validity from conventional style.
````
