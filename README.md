# Quantium Retail Strategy and Analytics

## Project overview

This project analyses customer chip-purchasing behaviour and evaluates a retail trial conducted across three stores.

The project was completed in Python as part of the Quantium Data Analytics Job Simulation on Forage.

## Business objectives

The analysis addresses the following questions:

- Which customer segments contribute the most chip sales?
- Are sales driven by customer volume, purchase quantity, or price?
- Which brands and pack sizes are preferred by important customer segments?
- Did trial stores 77, 86, and 88 perform better than comparable control stores?
- Should the trial strategy be expanded?

## Tools used

- Python
- pandas
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Task 1: Customer analytics

### Data preparation

The analysis included:

- removing duplicate transactions;
- converting Excel serial dates;
- removing salsa products;
- removing a bulk-purchase outlier;
- deriving pack size;
- standardizing brand names;
- joining transaction and customer data.

The final prepared dataset contained 246,739 chip transaction records.

### Key findings

- Budget Older Families generated the highest total sales.
- Mainstream Young Singles/Couples were a high-value customer segment.
- Older and Young Families purchased the most chip units per customer.
- Mainstream Young Singles/Couples paid the highest average price per unit.
- The target segment showed stronger affinity for Kettle, Doritos, Pringles, Tyrrells, Twisties, and Tostitos.
- The target segment also over-indexed on larger pack sizes.

## Task 2: Trial-store analysis

Trial stores were matched with control stores using correlation and magnitude similarity.

| Trial store | Control store |
|---:|---:|
| 77 | 233 |
| 86 | 155 |
| 88 | 237 |

### Results

| Store | Average sales uplift | Significant months | Primary driver | Assessment |
|---:|---:|---:|---|---|
| 77 | 33.40% | 2 of 3 | More purchasing customers | Successful |
| 86 | 11.89% | 1 of 3 | More purchasing customers | Mixed |
| 88 | 14.65% | 2 of 3 | More transactions per customer | Successful |

## Strategic recommendations

- Protect sales volume through family-oriented value and multi-buy promotions.
- Target Mainstream Young Singles/Couples with branded and larger-pack products.
- Replicate the successful trial mechanics used in stores 77 and 88.
- Review pricing, product mix, and trial execution in store 86.

## Repository structure

```text
notebooks/
    01_customer_analytics.ipynb
    02_trial_store_analysis.ipynb

reports/
    figures/
        task1/
        task2/

data/
    README.md

README.md
requirements.txt
.gitignore


## Author

Neha Singh