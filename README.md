**1. Sales Analysis: Filter Direction with DAX CROSSFILTER (Power BI)**

A practice project showing how to answer "how many unique X per Y" questions on a star schema **without** turning on bidirectional relationships in the model.

 The problem
With single-direction relationships, a filter on one dimension (e.g. Region) reaches the fact table but stops there. Counting customers from the customer dimension then returns the same number on every row.

 The solution
`CROSSFILTER` enables both directions inside one measure only, so the model stays unchanged.

```DAX
Customers =
CALCULATE (
    DISTINCTCOUNT ( Dim_Customers[Customer_ID] ),
    CROSSFILTER ( Fact_Orders[Customer_ID], Dim_Customers[Customer_ID], BOTH ),
    Fact_Orders   -- count only records that have orders, including in the total
)
```

 Data model
Fact table `Fact_Orders` (8 orders) with dimensions `Dim_Customers`, `Dim_Products`, `Dim_Stores`, `Dim_Employees` and `Dim_Date`. All relationships are many-to-one, single direction.

 Results

| Question | Finding |
|---|---|
| Customer reach by region | South 3, East 2, West 2 |
| Customers by category | Electronics 4, Accessories 3 |
| Product variety by department | Sales 4, Retail 2 |
| Months each product sold in | Laptop 3, Keyboard 2, Monitor 2, Headphones 1 |

 What I learned
- Totals are not row sums. Categories show 4 and 3, but the total is 4 because three customers bought from both.
- Totals can include inactive records. Without the `Fact_Orders` filter the customer total is 5, counting one customer who never ordered.

 Limitations
Very small practice dataset, so the numbers demonstrate DAX behaviour, not business trends.

Tools
Power BI Desktop, DAX


**2. Hospital Visit Analysis (Power BI, DAX CROSSFILTER)**

A practice project that analyses patient reach, doctor activity and treatment variety on a hospital star schema.

> Data is synthetic (AI-generated) and contains no real patient records.

 Data model

| Table | Rows | Role |
|---|---|---|
| Fact_Visits | 120 | One row per visit, with bill amount |
| Dim_Patients | 20 | Patient details |
| Dim_Doctors | 8 | Doctor and experience |
| Dim_Departments | 5 | Department |
| Dim_Treatments | 8 | Treatment and type |
| Dim_Date | 45 | Date, month, quarter |

All relationships are many-to-one, single direction. `CROSSFILTER` switches direction only inside the measures that need it.

 Sample measure

```DAX
Unique Patients =
CALCULATE (
    DISTINCTCOUNT ( Dim_Patients[Patient_ID] ),
    CROSSFILTER ( Fact_Visits[Patient_ID], Dim_Patients[Patient_ID], BOTH ),
    Fact_Visits
)
```

 Key findings

| Question | Finding |
|---|---|
| Which departments reach the most patients? | General Medicine and Orthopedics (17 each) |
| Which month had the most unique patients? | May (16); March was lowest (6) |
| Which treatments depend on one doctor? | MRI Scan and Vaccination |
| Which department offers the most treatment types? | Orthopedics (4) |

 Suggested actions
- Plan backup cover for MRI Scan and Vaccination, since one doctor handles each.
- Investigate the March drop before drawing conclusions.

 Tools
Power BI Desktop, DAX





