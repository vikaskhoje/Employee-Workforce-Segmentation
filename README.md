# Employee Workforce Segmentation — Assignment 5442

## Files
- Employee_Segmentation_Report.docx — methodology, cluster profiles, findings and HR recommendations.
- PCA_Summary.docx — PCA scaling, explained variance and visualization interpretation.
- Workforce_Analytics_Dashboard.html — interactive dashboard (requires internet for Plotly CDN).
- Employee_Segmentation_Results.csv — supplied results dataset.
- PNG files — PCA and silhouette charts used in the reports.

## Open the dashboard
Open `Workforce_Analytics_Dashboard.html` in a modern browser. An internet connection is needed to load Plotly.

## Important limitations
- K-Means K=3 is the saved assignment solution. Among tested K values, K=2 has the best silhouette score (0.1162); K=3 scores 0.1088.
- Silhouette scores are low, so clusters overlap.
- PC1 + PC2 explain 33.55% of standardized feature variance.
- `Illustrative_Retention_Risk` is an illustrative field, not verified attrition outcomes.
- The data's salary currency/unit is not specified.
