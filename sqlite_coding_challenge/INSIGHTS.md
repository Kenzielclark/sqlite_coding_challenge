# INSIGHTS

- Tool used: Node.js with the `better-sqlite3` package. All queries were executed directly against `bais_sqlite_lab.db` to confirm results.
- Task 1 shows the top five lifetime spenders are Jacob Foster ($8,722.67), Ethan Gomez ($8,206.19), Sophia Ahmed ($5,471.57), Lucas Hale ($4,438.25), and Emma Young ($4,409.83).
- Task 2 confirms Electronics is the largest revenue source at $25,364.23, followed by Furniture at $12,712. Grocery and Stationery contribute much smaller revenue totals ($405.72 and $319.24 respectively).
- The Delivered-only variant of Task 2 maintains the same category ranking, with Electronics still highest ($13,616.93) and Furniture second ($8,750.00), which indicates the revenue pattern is stable even when restricting to completed orders.

## Exact Results

### Task 1 — Top 5 customers by total spend
| Customer | Total Spend |
| --- | ---: |
| Jacob Foster | $8,722.67 |
| Ethan Gomez | $8,206.19 |
| Sophia Ahmed | $5,471.57 |
| Lucas Hale | $4,438.25 |
| Emma Young | $4,409.83 |

### Task 2 — Revenue by product category
| Category | Revenue |
| --- | ---: |
| Electronics | $25,364.23 |
| Furniture | $12,712.00 |
| Grocery | $405.72 |
| Stationery | $319.24 |

### Task 2 variant — Delivered orders only
| Category | Revenue |
| --- | ---: |
| Electronics | $13,616.93 |
| Furniture | $8,750.00 |
| Grocery | $260.82 |
| Stationery | $144.90 |

### Task 3 — Employees above department average
| First Name | Last Name | Department | Salary | Department Average |
| --- | --- | --- | ---: | ---: |
| Farah | Garcia | Finance | $91,000 | $89,500 |
| Maya | Bennett | IT | $112,000 | $105,333.33 |
| Carol | Singh | Marketing | $65,000 | $61,500 |
| Kira | Patel | Operations | $61,000 | $60,500 |
| Alice | Nguyen | Sales | $72,000 | $61,000 |

### Task 4 — Cities with Gold customers
| City | Gold Customer Count |
| --- | ---: |
| Tampa | 4 |

### Task 4 extension — Loyalty distribution by city
| City | Gold | Silver | Bronze |
| --- | ---: | ---: | ---: |
| Tampa | 4 | 0 | 0 |
| Brandon | 0 | 1 | 0 |
| Clearwater | 0 | 0 | 1 |
| Lakeland | 0 | 0 | 1 |
| Orlando | 0 | 0 | 1 |
| Sarasota | 0 | 1 | 0 |
| St. Petersburg | 0 | 1 | 0 |

- Task 3 identifies five employees earning above their department average: Farah Garcia in Finance, Maya Bennett in IT, Carol Singh in Marketing, Kira Patel in Operations, and Alice Nguyen in Sales.
- Task 4 shows Gold loyalty is highly concentrated in a single city: Tampa has all 4 Gold customers in the dataset, while no other city has Gold customers.
- The loyalty distribution by city highlights a geographic concentration of premium loyalty: Tampa has 4 Gold customers, and the remaining cities only have Silver or Bronze customers.
- Overall, the data suggest a strong Electronics revenue base, a clear set of high-value customers, a few employees who out-earn their department averages, and a loyalty program that is most effective in Tampa.
