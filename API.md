# Reporters

1. ClassificationReport(y_score: List[float], y_true: List[float], date_index: Optional[List[DateTime]])
2. RegressionReport(y_pred: List[float], y_true: List[float], date_index: Optional[List[DateTime]])
3. MultiLabelReport(y_pred: Matrix[float], y_true: Matrix[float], date_index: Optional[List[DateTime]])
4. RankingReport(y_pred: OrderedList[object], y_true: OrderedList[object])
5. RankingReport(y_pred: OrderedList[int])  (Receives a list with the actual positions re-ordered)

Each reporter will:
1. Calculate Metrics
2. Generate Plots
3. (Optional) HTML Report