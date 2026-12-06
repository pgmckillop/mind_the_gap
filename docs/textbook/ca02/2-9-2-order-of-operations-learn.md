---
title: 2.9.2 Order of operations
description: Determine the correct order of operations in calculations and processes to produce accurate outputs and avoid errors.
---

# 2.9.2 Order of operations

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-2-order-operations.md)

!!! info "Learn and practise"
Read the explanations and **Worked examples**, then complete **Your turn** before opening **Check your answer**. Predict calculation results before running the code.

    Revisit [Logical order of actions](2-9-1-logical-order-of-actions-learn.md) for sequence, selection and iteration. This page focuses on ordering operations within calculations and processes.

## What you will learn

You will determine the order of operations in calculations and processes to:

- Produce accurate outputs.
- Avoid errors.

This addresses **2.9.2**. You will interpret arithmetic expressions, use parentheses to express intended grouping, order dependent calculations and check conditions before operations that may fail.

## Start with a problem

A session costs £8 per person. A booking has three adults and two children, all charged the same price.

```python
fee = 3 + 2 * 8
```

The required fee is £40, but this expression produces £19. The values and operators are individually reasonable; their grouping does not represent the requirement.

A program can complete without an exception and still produce the wrong result. Correct ordering is therefore a matter of interpreting the requirement, not merely writing an expression that runs.

## Arithmetic precedence and grouping

### Explanation

**Operator precedence** determines how an expression is grouped when parentheses do not specify a different grouping. In ordinary arithmetic, multiplication and division take priority over addition and subtraction.

For the Python arithmetic used here:

| Priority                  | Operations                | Example       |
| ------------------------- | ------------------------- | ------------- |
| Explicit grouping         | Parenthesised expressions | `(3 + 2) * 8` |
| Powers                    | `**`                      | `2 ** 3`      |
| Multiplicative operations | `*`, `/`, `//`, `%`       | `12 / 3 * 2`  |
| Additive operations       | `+`, `-`                  | `10 - 4 + 1`  |

Parentheses can contain expressions with their own precedence rules. Work through the innermost grouping first when tracing a numerical calculation.

This table covers the operators needed for these examples, not Python's complete precedence rules. In particular, powers have additional rules involving unary signs; this page uses positive operands in its power example.

!!! example "Worked example — calculate the combined quantity first"
`python
    adults = 3
    children = 2
    price_per_person = 8
    fee = (adults + children) * price_per_person
    print(fee)
    `

    1. The parentheses group the total number of people: `3 + 2 = 5`.
    2. Multiply that total by the price: `5 * 8 = 40`.
    3. The displayed fee is `40`.

    Without parentheses, `3 + 2 * 8` groups as `3 + (2 * 8)`, producing `19`.

Parentheses should express the intended calculation. Adding them in arbitrary places can change the meaning rather than improve it. Compare the expression with the requirement before deciding where they belong.

### Equal precedence does not mean “choose any order”

Multiplication and division have equal precedence and group from left to right. Addition and subtraction also have equal precedence and group from left to right.

!!! example "Worked example — interpret left-to-right grouping"
| Expression | Grouping | Result |
|---|---|---|
| `12 / 3 * 2` | `(12 / 3) * 2` | `8.0` |
| `12 / (3 * 2)` | Division by the grouped product | `2.0` |
| `10 - 4 + 1` | `(10 - 4) + 1` | `7` |
| `10 - (4 + 1)` | Subtract the grouped sum | `5` |

    A mnemonic such as BIDMAS must not be interpreted as “division always before multiplication” or “addition always before subtraction”. These paired operations share a precedence level.

    Python powers group from the right: `2 ** 3 ** 2` means `2 ** (3 ** 2)`, producing `512`. Use explicit parentheses when grouping could be misunderstood.

!!! warning "Common mistake — work through every expression from left to right"
Left-to-right grouping applies to the equal-precedence arithmetic groups described above. It does not override multiplication's priority over addition or Python's right-grouping powers.

## Calculate the intended average

!!! example "Worked example — divide the complete total"
Three test scores are `12`, `15` and `18`. Their mean should be the sum divided by three.

    | Expression | Meaning | Result |
    |---|---|---|
    | `12 + 15 + 18 / 3` | Divide only the last score, then add | `33.0` |
    | `(12 + 15 + 18) / 3` | Divide the complete total | `15.0` |

    A clearer multi-step version is:

    ```python
    scores = [12, 15, 18]
    total = sum(scores)
    mean = total / len(scores)
    print(mean)
    ```

    The intermediate `total` makes the intended grouping visible. It must be calculated before it is used to find the mean.

Using several statements can improve clarity, but it does not remove dependencies. Calculating `mean` before establishing the correct `total` still produces an incorrect process or an error.

## Order dependent calculations from the requirement

### Explanation

Some process rules specify which amount a later operation must use. A discount might apply to an item subtotal while a booking charge is excluded. Reversing those operations changes the result.

!!! example "Worked example — discount before adding an excluded charge"
Requirement: reduce the £40 session subtotal by 10%, then add a £3 booking charge. The booking charge is not discounted.

    ```python
    subtotal_pence = 4000
    discount_percent = 10
    booking_charge_pence = 300

    discount_pence = subtotal_pence * discount_percent // 100
    discounted_subtotal_pence = subtotal_pence - discount_pence
    total_pence = discounted_subtotal_pence + booking_charge_pence
    print(total_pence)
    ```

    | Stage | Calculation | Amount |
    |---|---|---|
    | Discount | 10% of £40 | £4 |
    | Discounted subtotal | £40 − £4 | £36 |
    | Final total | £36 + £3 | £39 |

    If the program adds the charge before applying the discount to the combined amount, it produces £38.70. That calculation discounts the charge and violates the stated rule.

    Integer pence keep this example exact. All percentage calculations here produce whole pence. The `//` operation would discard a fractional penny; a real pricing requirement must specify the rounding rule before that approach is used with other amounts.

Do not assume that every change of order changes the outcome. Some operations produce the same result when rearranged under suitable conditions. The task is to determine the required grouping and dependencies, not invent an ordering restriction where none is needed.

## Check before an operation that may fail

### Explanation

Error avoidance can require one operation to establish that another is permitted. A check placed after a failing calculation is too late to prevent it.

!!! example "Worked example — avoid dividing by zero"
Requirement: return the mean of supplied numeric scores, or `None` if no scores are supplied.

    ```python
    def mean_score(scores):
        count = len(scores)
        if count == 0:
            return None
        total = sum(scores)
        return total / count
    ```

    | Input | Relevant processing | Result |
    |---|---|---|
    | `[12, 15, 18]` | Count is 3; calculate total and divide | `15.0` |
    | `[]` | Count is 0; return before division | `None` |

    Dividing first and checking `count` afterwards would still raise `ZeroDivisionError` for the empty input. The check must control whether division occurs.

    This function assumes a collection of appropriate numeric values. It does not validate arbitrary object types or implement an entire user interface.

### Convert before applying a numeric range check

A value collected as text must be interpreted appropriately before numeric processing. Attempting a numeric comparison with text can cause an error, while comparing two text values uses text ordering rather than the intended numeric rule.

!!! example "Worked example — conversion and range checking"
The input to this function is a string. Accept a whole-number quantity from 1 through 6 inclusive.

    ```python
    def parse_quantity(text):
        try:
            quantity = int(text)
        except ValueError:
            return None

        if 1 <= quantity <= 6:
            return quantity
        return None
    ```

    `"3"` returns integer `3`. `"three"` returns `None` after conversion fails. `"7"` converts successfully but returns `None` after the range check.

    The order is: attempt conversion, handle failure, then check the converted value. A caller must interpret `None` as rejection and avoid using it as a booking quantity.

This example illustrates an ordering dependency. [Robust code](2-10-robust-code-learn.md) develops input handling and meaningful error messages in more detail.

## Trace intermediate values

### Explanation

When an output is wrong, record intermediate values rather than inspecting only the final result. This helps identify where the calculation first diverges from the requirement.

| Check               | Question                                                      |
| ------------------- | ------------------------------------------------------------- |
| Inputs              | Are the intended values and types available?                  |
| Grouping            | Does the expression represent the required calculation?       |
| Intermediate values | Is each stage correct before its result is reused?            |
| Preconditions       | Does a check prevent an unsafe operation before it occurs?    |
| Output              | Does the displayed value represent the completed calculation? |

A sensible-looking answer is not sufficient evidence. The incorrect £38.70 total is close to £39, but it applies the wrong charging rule.

!!! warning "Common mistake — fix only the displayed answer"
Formatting or rounding an incorrect result does not correct the operation order. Trace the underlying calculation and repair the grouping or dependency that caused the mismatch.

## Your turn

!!! question "Your turn — determine the order"
**A. Group a calculation**

    Four adults and three children each pay £6. Predict the result of `4 + 3 * 6`, then write an expression for the correct combined fee. Explain why the grouping matters.

    **B. Equal-precedence operations**

    Determine the results of `20 / 5 * 2` and `20 / (5 * 2)`. Explain the difference.

    **C. Follow the charging rule**

    A £60 subtotal receives a 20% discount. A £4 service charge is added afterwards and is not discounted. Calculate the correct total. Calculate the result of incorrectly discounting the combined subtotal and charge. Explain the mismatch.

    **D. Prevent an error**

    The following should return `None` for an empty collection and otherwise return its mean. Identify the ordering fault and correct it.

    ```python
    def mean_value(values):
        result = sum(values) / len(values)
        if len(values) == 0:
            return None
        return result
    ```

    **E. Verify by execution**

    Run your corrected mean function with `[10, 20]`, `[5]` and `[]`. State the expected results before running it and record actual results separately.

??? success "Check your answer — order of operations"
**A. Combined fee**

    `4 + 3 * 6` produces `22`. The correct expression is `(4 + 3) * 6`, producing `42`. The complete quantity must be grouped before multiplication by the price.

    **B. Grouping**

    `20 / 5 * 2` groups as `(20 / 5) * 2`, producing `8.0`. `20 / (5 * 2)` divides by `10`, producing `2.0`.

    **C. Charging rule**

    The discount is £12, leaving £48. Adding the £4 charge produces **£52**. Incorrectly reducing the combined £64 by 20% produces **£51.20**, because it discounts the charge too. The £0.80 difference is 20% of the excluded £4 charge.

    **D. Correct the precondition order**

    ```python
    def mean_value(values):
        count = len(values)
        if count == 0:
            return None
        return sum(values) / count
    ```

    The original performs division before checking for zero values. The correction returns before division when the collection is empty.

    **E. Expected results**

    `[10, 20]` should return `15.0`, `[5]` should return `5.0`, and `[]` should return `None`. Compare these expectations with your own execution record. These selected cases do not establish handling of non-numeric inputs.

## Check your understanding

1. What does operator precedence determine?
2. How do parentheses affect a calculation?
3. Why should division and multiplication not be treated as separate priority levels in the arithmetic examples here?
4. Why might a correct-looking expression still fail to meet a process requirement?
5. Why must the zero-count check occur before calculating an average?
6. How can intermediate values help locate an ordering error?

??? success "Check your answer — understanding questions" 1. How an expression is grouped when explicit parentheses do not establish a different grouping. 2. They specify which operations belong together, such as summing all quantities before multiplying by a price. 3. They have equal precedence and group from left to right. Performing every division first would misinterpret some expressions. 4. Its grouping may apply a rule to the wrong amount, such as discounting a charge that should be excluded. 5. Division by zero fails before a later check could prevent it. The check must control whether division occurs. 6. They reveal the first stage that differs from the requirement, helping distinguish incorrect input, grouping and later processing.

## Revision checklist

- I can determine an operation order that matches a stated requirement.
- I can apply precedence and explicit grouping to arithmetic expressions.
- I can interpret equal-precedence multiplication/division and addition/subtraction.
- I can group a total before dividing it to find a mean.
- I can order dependent calculations, including a discount and an excluded charge.
- I can place checks before operations that could fail.
- I can distinguish text conversion from numeric validation.
- I can trace intermediate values and explain why an output is inaccurate.
- I can verify ordinary and relevant error cases without claiming exhaustive coverage.

[![Open the revision reference](../../assets/icons/revision_lists_256x40.svg){width="256"}](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-2-order-operations.md)

[Revisit Logical order of actions](2-9-1-logical-order-of-actions-learn.md) · [Revision reference: selecting data structures](../../ca102-intro-to-programming/2-09-design-considerations-practices/2-9-3-select-structures.md)

## Source basis

Pearson. (2025). _T Level Technical Qualification in Digital Software Development (Level 3)_ (Version 1.0), 2.9.2, printed p. 17, PDF p. 26.

Pearson. (n.d.). _Guide to content depth: Core component_, guidance for 2.9.2.

The specification establishes scope: order operations in calculations and processes to ensure accurate outputs and avoid errors. Scenarios, code and questions are original teaching material, not official assessment questions. Python arithmetic illustrates application within that scope; the precedence table is not a complete language reference.
