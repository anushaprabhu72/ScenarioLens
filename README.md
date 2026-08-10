ScenarioLens

**AI-powered scenario analysis assistant for finance professionals.**

ScenarioLens compares base, upside and downside financial outcomes when important
business assumptions change.

The project demonstrates how AI can reduce repetitive modelling and reporting work while
keeping assumption-setting, business context and financial judgement with finance
professionals.

## Business Problem

Finance teams frequently need to understand how changes in volume, pricing, cost and
other assumptions could affect future financial performance.

Preparing multiple scenarios manually can involve repeatedly changing assumptions,
recalculating outputs and summarising the implications for management.

ScenarioLens supports this process by organising assumptions, calculating scenario
outcomes and producing a structured first draft for review.

## What ScenarioLens Does

- Analyses base, upside and downside assumptions
- Calculates financial outcomes under each scenario
- Compares results against the base case
- Identifies the assumptions with the greatest impact
- Performs simple sensitivity analysis
- Highlights risks and opportunities
- Generates management questions

ScenarioLens Complete Guide

- Suggests possible actions for consideration
- Lists missing information and limitations

## What ScenarioLens Does Not Do

ScenarioLens does not predict which scenario will occur.
The outputs depend entirely on the assumptions provided. The tool does not assign
probabilities, validate commercial assumptions or replace forecasting governance and
professional judgement.

## How It Works

1. The user uploads a financial assumptions file.
2. ScenarioLens validates the available inputs.
3. It identifies missing or inconsistent assumptions.
4. It calculates the financial outcome under each scenario.
5. It compares the upside and downside cases with the base case.
6. It identifies key drivers, risks and opportunities.
7. It generates management questions and possible responses.
8. It states the information still required and the limitations of the analysis.

## Sample Input

| Assumption | Base | Upside | Downside |
|---|---:|---:|---:|
| Sales volume | 10,000 | 11,500 | 8,500 |
| Selling price | 1,000 | 1,040 | 950 | ₹ ₹ ₹
| Variable cost per unit | 620 | 600 | 650 | ₹ ₹ ₹
| Fixed costs | 3,000,000 | 2,900,000 | 3,200,000 | ₹ ₹ ₹

All sample data is fictional and has been created solely for demonstration purposes.

## Sample Output

ScenarioLens produces:
- An executive summary
- An assumptions comparison
- Scenario-level financial results
- A comparison against the base case
- Key-driver analysis
- Risks and opportunities
- Management questions
- Possible management actions
- Information still required
- Limitations

See the `outputs` folder for a complete example.

## Screenshots

### 1. Input Assumptions

![Input assumptions](screenshots/01-input-assumptions.png)

### 2. Scenario Comparison

![Scenario comparison](screenshots/02-scenario-comparison.png)

### 3. Key Drivers

ScenarioLens Complete Guide

![Key drivers](screenshots/03-key-drivers.png)

### 4. Management Actions

![Management actions](screenshots/04-management-actions.png)

### 5. Information Still Required

![Information required](screenshots/05-information-required.png)

## Prompt Design Principles

ScenarioLens was designed to:
- Separate assumptions from calculations
- Avoid presenting scenarios as forecasts
- Label AI-proposed assumptions as illustrative
- Request missing business context
- Explain the relationship between assumptions and results
- Highlight uncertainty
- Produce concise, management-ready analysis

The detailed instructions are available in the `prompts` folder.

## Testing

The assistant was tested using:
- Complete three-scenario models
- Missing assumptions
- Downside operating losses
- Aggressive upside assumptions
- Zero-revenue scenarios
- Conflicting assumptions
- One-variable sensitivity analysis
- Incomplete business context

The test cases and results are documented in the `testing` folder.

## Key Learning

Building ScenarioLens reinforced that AI can calculate and compare financial outcomes
quickly, but it cannot independently determine whether the underlying assumptions are
realistic.

Scenario analysis is only as useful as the assumptions behind it. AI can reduce
repetitive modelling and organise the first draft of the analysis, while finance
professionals remain responsible for challenging assumptions, understanding business
context and supporting management decisions.

## Limitations

- Results depend on the quality of the assumptions provided.
- The assistant cannot verify whether commercial assumptions are realistic.
- It does not predict which scenario will occur.
- It does not assign probabilities unless supplied by the user.
- Complex financial models may require preprocessing.
- Outputs require review by a finance professional.
- Confidential data should not be uploaded without appropriate approval.

## Future Improvements

ScenarioLens Complete Guide

- Multi-period scenario modelling
- Cash-flow and liquidity scenarios
- Working-capital analysis
- Break-even analysis
- Monte Carlo simulation
- Power BI integration
- ERP integration
- Automated rolling forecasts
- Scenario trigger monitoring
- Industry-specific assumption libraries

## Tools Used

- ChatGPT Custom GPT
- Microsoft Excel
- GitHub

## Try the Assistant

[Open ScenarioLens](PASTE-GPT-LINK-HERE)

## Disclaimer

This project is a portfolio demonstration created using fictional data. It does not
constitute financial advice and is not intended to replace professional review,
forecasting governance or management judgement.
