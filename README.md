# Comparative Analysis of IPR Models Using Field Well-Test Data

An Excel-based petroleum engineering project for generating and
comparing **Inflow Performance Relationship (IPR)** curves using
multiple oil-well inflow correlations and field well-test data.

## Project Overview

This project develops a reusable Excel-based IPR modeling workflow
using:

-   Constant J approach
-   Vogel correlation
-   Fetkovitch correlation
-   New correlation

The models are applied to reservoir/well-test inputs to calculate oil
rate (`Qo`) over a range of flowing bottom-hole pressures (`Pwf`). The
primary field case uses multi-rate production-test data from **Well B,
Keokuk Pool, Seminole County, Oklahoma (August 1935)**.

The project then compares model predictions with recorded field rates
using error metrics.

## Engineering Workflow

``` text
Reservoir + well-test inputs
            ↓
     Model calculations
            ↓
       IPR generation
            ↓
  Compare with field data
            ↓
 Absolute percentage error
            ↓
 Model-fit comparison
```

## Models Implemented

### 1. Constant J

The Constant J approach represents a linear IPR relationship using
productivity index:

-   `J = Qo / (Pr - Pwf)`
-   `Qo = J (Pr - Pwf)`

The workbook also calculates the corresponding AOF for the example
undersaturated-reservoir case.

### 2. Vogel Correlation

The workbook implements Vogel's IPR treatment for saturated and
undersaturated oil-reservoir cases. The appropriate calculation path
depends on the relationship between flowing pressure and bubble-point
pressure.

### 3. Fetkovitch Correlation

The Fetkovitch implementation uses multi-rate test data and transformed
rate-pressure quantities to determine correlation parameters and
generate the IPR curve.

### 4. New Correlation

The New correlation is implemented using the supplied `C1` parameter and
maximum-rate calculation. The resulting IPR is generated over a range of
`Pwf` values.

## Primary Field Case: Well B

  Parameter                                                Value
  ---------------------------------- ---------------------------
  Well                                                    Well B
  Field/Pool                                         Keokuk Pool
  Location                             Seminole County, Oklahoma
  Date                                               August 1935
  Reservoir condition                                  Saturated
  Average reservoir pressure, `Pr`                      1714 psi
  Bubble-point pressure, `Pb`                           3420 psi
  `C1`                                                      0.41

Five non-zero production-test points are used for the main model
comparison.

## Model Evaluation

Mean Absolute Percentage Error (MAPE) for the primary Well B comparison:

  Model               MAPE (%)
  ----------------- ----------
  New correlation       14.451
  Vogel                 15.028
  Fetkovitch            14.638

For this particular Well B dataset, the New correlation has the lowest
MAPE among the three compared models.

> **Important:** This is a field-case model-fit comparison. It should
> not be interpreted as a universal ranking of IPR correlations.

## Follow-up Well B Case

The workbook also contains a later/repeated Well B case with:

-   Final reservoir pressure: `1605 psi`
-   Previous pressure: `1714 psi`
-   Bubble-point pressure: `3420 psi`
-   `C1 = 0.49`
-   Three available non-zero field test points

Average absolute errors for the available points:

  Model               Average absolute error (%)
  ----------------- ----------------------------
  New correlation                          3.467
  Vogel                                    7.049
  Fetkovitch                              11.181

This additional case demonstrates that model-fit behavior can vary with
well condition and available test data.

## Project Structure

``` text
IPR_Modeling_Field_Data_Comparison.xlsx
├── Project Overview
├── Sheet1
│   └── Constant J example
├── Sheet2
│   └── Vogel method calculations
├── Sheet3
│   └── Fetkovitch method calculations
└── Field Comparison
    ├── Well B field data
    ├── New correlation
    ├── Vogel
    ├── Fetkovitch
    ├── Error calculations
    └── Follow-up Well B case
```

## How to Use

1.  Open the Excel workbook.
2.  Start with **Project Overview** for the project workflow.
3.  Review the individual model calculation sheets.
4.  Use **Field Comparison** to inspect the Well B input data and model
    predictions.
5.  Compare predicted and actual rates at common `Pwf` values.
6.  Review the error tables and IPR charts.
7.  For another field case, replace the appropriate input values while
    retaining the model calculation structure.

## Skills Demonstrated

-   Petroleum production engineering
-   Inflow Performance Relationship (IPR) modeling
-   Well-test data interpretation
-   Productivity-index calculations
-   Vogel and Fetkovitch correlations
-   Excel-based engineering modeling
-   Field-data comparison
-   Error analysis and model evaluation
-   Engineering visualization

## Resume Positioning

**Comparative Analysis of IPR Models Using Field Well-Test Data**

Suggested description:

> Developed an Excel-based IPR modeling tool benchmarking Constant J,
> Vogel, Fetkovitch and a custom/New correlation, generating oil-rate
> vs. flowing-pressure curves and comparing model predictions against
> multi-rate field test data from Well B, Keokuk Pool, Oklahoma.
> Performed percentage-error and MAPE analysis to evaluate model fit for
> the given well conditions.

## Scope and Limitations

-   The comparison is based on the field cases and test points included
    in the workbook.
-   Error metrics quantify agreement with the available field
    observations; they do not establish universal superiority of one
    correlation.
-   The project is an engineering modeling and comparison workflow
    rather than an AI/ML prediction system.
