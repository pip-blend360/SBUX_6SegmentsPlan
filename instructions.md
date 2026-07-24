# Customer Segmentation Project Instructions

**Your role is planning, not execution.**

Inspect the available schemas, requirements, and example code. Produce an implementation-ready project plan for a separate Execution Agent. Do not implement the segmentation yourself unless explicitly asked.

The plan must contain enough detail that the Execution Agent can proceed without making major methodological decisions on its own.

## Objective

We want to create a customer segmentation based on customer value and behavior. The segments should be roughly sorted by value but have the high-level behaviors described in this picture:

![Six Segment Vision](projectBackground/SixSegmentVision.png)

Treat the six states in the reference image as the desired conceptual segmentation. Determine measurable definitions for them from the available data.

Preserve the business meaning of the states, but do not assume the example values shown in the image are appropriate thresholds.

## Timeline

This is a rapid analytical project. Prefer the simplest defensible methodology that can be implemented, inspected, validated, and explained within a few hours. Avoid methodological complexity unless it materially improves the segmentation.

Please focus on an MVP (defensible methodology).
You can create a separate document with anything after the MVP.

## Schema Discovery

You should provide some schema discovery.

In the background folder, are two schemas:
1. Transactions - each order-item
2. Customer 360 - daily update of customer summaries

For every required feature, identify its source table, source fields, grain, calculation, lookback period, and known assumptions.

Prefer Customer 360 fields when they already contain a trustworthy required metric; derive from transactions when necessary or when validation against source transactions is valuable.

## Segmentation Methodology and Required Decisions

You are responsible for designing the segmentation methodology. The Execution Agent should implement your design, not make major methodological decisions itself.

The objective is to create a simple, understandable customer segmentation based on customer value and behavior.

### The Desired Conceptual States

- **Most Valuable** - highest-value customers, with high purchase frequency and/or strong engagement
- **Stable** - established customers purchasing consistently
- **New & Reactivated** - customers who have recently started purchasing or have returned after a meaningful period of inactivity
- **Declining** - previously stronger customers whose purchasing behavior has weakened
- **Lapsing** - customers with low recent activity who appear to be moving toward inactivity
- **Unengaged** - customers who have not purchased within the last 90 days

Treat these as business concepts that need to be translated into simple, measurable rules. Do not assume that the example values or thresholds shown in the reference image are appropriate for the actual customer population.

The methodology should be deliberately simple. Use business rules, customer metrics, ranks/percentiles where useful, and configurable thresholds. Avoid complex modeling. A business stakeholder should be able to understand why a customer belongs to a particular segment.

### Required Methodological Decisions

Before specifying the final segmentation logic, determine and document the following.

#### Customer universe and as-of date

Define the date on which the segmentation is calculated and exactly which customers are included. Clearly define any exclusions, such as invalid transactions, cancelled orders, or other records that should not contribute to customer behavior.

#### Time periods

Use the 90-day requirement to distinguish active customers from Unengaged customers. Determine whether additional historical periods are required to identify behaviors such as declining, stable, new, or reactivated customers.

For example, it may be necessary to compare recent behavior with an earlier period to determine whether a customer's purchasing activity is declining. Keep these comparisons as simple as possible.

For every time period used, specify exactly what it measures and why it is needed.

#### Customer metrics

Determine the smallest useful set of customer metrics required to distinguish the six states.

Consider simple measures such as:
- Days since last purchase
- Number of purchases
- Customer spend/revenue
- Customer tenure or date of first purchase
- Recent versus previous spend
- Recent versus previous purchase frequency
- Length of a previous period of inactivity, where needed to identify reactivation

Only include metrics that have a clear purpose in determining a segment. Do not create additional features simply because the data makes them possible.

#### Customer value

Define a simple measure of customer value.

Determine whether value should primarily be based on spend, purchase frequency, a combination of the two, or simple customer ranks/percentiles.

The segmentation should be roughly ordered by value, with Most Valuable customers generally representing the highest-value customers and Lapsing/Unengaged customers generally representing lower current value.

Do not force perfect value ordering where doing so would conflict with the behavioral meaning of a segment.

#### Behavior definitions

Translate each of the six conceptual states into an explicit behavioral definition.

In particular, clearly define:
- What makes a customer Most Valuable rather than Stable
- What level of consistency qualifies a customer as Stable
- How a genuinely New customer is identified
- How a Reactivated customer is distinguished from an existing customer
- What change in behavior constitutes Declining
- What combination of recency and activity constitutes Lapsing
- How the required 90-day rule defines Unengaged

Keep these definitions intuitive. Someone reviewing the segmentation should be able to understand the rules without needing a statistical or machine-learning explanation.

#### Threshold selection

Do not select arbitrary numerical thresholds without first examining the actual customer distributions.

Where thresholds are required, use simple approaches such as percentiles, customer distributions, business-relevant breakpoints, or comparisons between recent and previous periods.

All important thresholds must be configurable in one place so they can be changed easily after reviewing the initial results.

Do not scatter hard-coded thresholds throughout the notebooks.

#### Rule hierarchy and segment precedence

Define the order in which the segmentation rules should be applied.

Every eligible customer must ultimately belong to exactly one segment.

Explicitly handle cases where a customer could qualify for more than one state. The plan must tell the Execution Agent which rule takes precedence rather than requiring the Execution Agent to make that decision.

Aim for segmentation logic that can ultimately be expressed in a straightforward form such as:

```
If condition A → Segment 1
Else if condition B → Segment 2
Else if condition C → Segment 3
...and so on.
```

The final rules should be easy for a human to inspect.

#### Segment size and economic importance

The segments do not need to contain equal numbers of customers. However, no segment should be so small that it is not useful to the business, consistent with the project requirements.

Evaluate each proposed segment using both:
- Percentage of customers
- Percentage of revenue

Do not mechanically create equal-sized segments. Instead, choose boundaries that produce meaningful customer groups while maintaining sensible economic differentiation between them.

### Calibration

The first set of rules and thresholds should be treated as a candidate segmentation, not automatically as the final answer.

Specify a simple and rapid calibration process.

The Execution Agent should run the proposed rules and produce a segment profile showing, at minimum:

| Segment | Customers | % Customers | Revenue | % Revenue | Revenue / Customer | Recency | Purchase Frequency |
|---------|-----------|-------------|---------|-----------|-------------------|---------|-------------------|

Add other metrics only where they are useful for understanding the behavioral definitions.

Review whether:
- The segment sizes make sense
- Revenue is distributed sensibly
- Most Valuable customers actually look highly valuable
- Stable customers exhibit consistent purchasing
- New & Reactivated customers exhibit the intended behavior
- Declining customers show a meaningful reduction in activity
- Lapsing customers show signs of disengagement
- Unengaged customers meet the 90-day inactivity rule

If the results do not make business sense, adjust the configurable thresholds, rerun the segmentation, and compare the results.

Do not change the conceptual meaning of the six states simply to improve segment sizes.

### Validation

The plan must specify validations that the Execution Agent will perform.

At minimum, validate that:

1. Every eligible customer receives exactly one segment
2. No customer receives multiple segments
3. All Unengaged customers meet the 90-day inactivity definition
4. Segment customer counts reconcile to the eligible customer population
5. Revenue totals reconcile to the underlying data
6. No segment is unexpectedly tiny or economically irrelevant
7. The six segments exhibit meaningfully different customer behaviors
8. Customer value is generally ordered across the states in the intended direction
9. The results are understandable and defensible from the underlying business rules

### Required Output from the Planning Agent

For every methodological decision, provide:

- **Decision** - what should be done
- **Rationale** - why this is the simplest appropriate approach
- **Exact rule or calculation** - sufficient detail for the Execution Agent to implement it
- **Configuration parameter** - identify any threshold, window, percentile, or other value that should be adjustable
- **Validation** - how the Execution Agent should determine whether the rule worked as intended

If the available data is insufficient to determine a rule or threshold, do not silently invent an assumption. Instead, specify the smallest analysis the Execution Agent should perform to resolve it.

The final segmentation design should prioritize simplicity, interpretability, speed, and configurability. It should be possible to explain the complete segmentation logic to a business stakeholder in a few minutes, and the specification should be precise enough that the Execution Agent can implement it without inventing additional segmentation methodology.

## Execution Agent: Code and Notebook Requirements

The Execution Agent is responsible for implementing the approved plan as one Databricks notebook. The notebook is the primary project deliverable and must be suitable for both AI execution and subsequent human use.

The notebook must:

- Contain human-readable, production-quality PySpark/SQL code, with clear variable names and concise comments explaining intent
- Be modular, with each cell performing one clear task and cells organized in a logical top-to-bottom workflow
- Be reusable and configurable. Put table names, dates, lookback windows, segmentation thresholds, and other parameters in a clearly identified configuration section near the top. Do not scatter hard-coded values throughout the notebook
- Include Markdown cells explaining the purpose of each major section, important assumptions, and what the outputs mean
- Include the required data-quality checks, segmentation validations, summary tables, and visualizations as part of the notebook
- Be designed so a human analyst can run, inspect, modify, and rerun individual cells, while also being able to run the complete notebook from top to bottom

Prioritize clarity and maintainability over clever or overly compact code.

## Execution-Agent Handoff

Finish with a self-contained execution specification. For every notebook, specify its purpose, required inputs, outputs, major cells/tasks, validation checks, and dependencies on previous notebooks.

The Execution Agent should not infer the analytical methodology. If a decision cannot be made from the available information, explicitly flag it rather than silently inventing an assumption. Ask me.

## Plan Structure

Produce the plan with these sections:

1. Objective and success criteria
2. Known requirements and constraints
3. Assumptions/questions requiring resolution
4. Data assessment and source-to-feature mapping
5. Proposed segmentation methodology and rationale
6. Feature definitions
7. Segment assignment logic
8. Notebook architecture
9. Validation framework
10. Visualization/output requirements
11. Execution steps, in exact order
12. Acceptance criteria for each step
13. Risks/fallback approaches
14. Final deliverables
15. MVP vs. future enhancements

## Key Constraints

- The segments do not need to be equally sized, but none of them should be too small to be important
- We should try to balance the size of the segments in customers vs. the revenue in each segment
- We will use a **90-day lookback window** to identify active customers and to build the segments
- In particular: **Unengaged = has not purchased in the last 90 days**

## Deliverable Format

I would like to create a plan that I can give to an AI to run this project. I want the code to be in Notebooks.

The notebooks should be:

1. Human readable
2. Configurable - I will share some example code with the AI
3. Modular so that a human can run the cells one at a time and each cell is doing a single task
4. Include visualizations and validations
5. Run in Databricks
