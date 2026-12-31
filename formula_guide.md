# Excel formula and PivotTable guide

## Calculation examples

| Metric | Example from first data row |
|---|---|
| Revenue | `=G6*I6*(1-J6)` |
| Cost | `=H6*I6` |
| Gross profit | `=K6-L6` |
| Margin | `=IFERROR(M6/K6,"n.a.")` |
| Month | `=TEXT(C6,"yyyy-mm")` |
| Regional revenue | `=SUMIFS(Transactions!$K$6:$K$725,Transactions!$D$6:$D$725,"North")` |
| Regional orders | `=COUNTIFS(Transactions!$D$6:$D$725,"North")` |
| Regional AOV | `=AVERAGEIFS(Transactions!$K$6:$K$725,Transactions!$D$6:$D$725,"North")` |

The yellow cell Dashboard!C5 drives the conditional calculations. All uses total amounts, while a named region uses SUMIFS, COUNTIFS and AVERAGEIFS. Gross margin is the ratio of total profit to total revenue, not the mean of percentages.

## Optional Desktop Excel PivotTables and slicers

1. Click a cell in the RetailOrders table on Transactions.
2. Select Insert → PivotTable → New Worksheet.
3. Drag Region to Rows and NetRevenue and GrossProfit to Values; set both to Sum.
4. Create a second PivotTable using Month as Rows and NetRevenue as Values.
5. Select a PivotTable, choose Insert Slicer, and add Region and Category. If both PivotTables share the same source cache, use Report Connections to connect the slicer.
6. Use Insert → PivotChart to create native PivotCharts if desired. Do not average the Margin column to obtain aggregate margin. Calculate total profit / total revenue.

These PivotTables/slicers are optional build instructions, not pre-existing native objects in the delivered workbook.
