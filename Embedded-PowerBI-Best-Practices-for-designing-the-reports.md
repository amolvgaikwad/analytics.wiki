This article provides recommendations for faster rendering of reports, dashboards, and tiles in your application. 
Optimizing the data sources, data models are the keys to improving performance and reducing the PowerBI cost.   
Ensure every calculation and data customization should be done on the database level and add only necessary data models to PowerBI datasets.
follow the below practices while implementing the PowerBI solution.

* Expose necessary tables and columns to datasets
* Implement incremental refresh
* Optimization of the queries
* limit the scheduled refresh frequency (While refreshing the dataset takes a good amount of memory)
* PowerBI Performance Analyzer - https://docs.microsoft.com/en-us/power-bi/desktop-performance-analyzer#displaying-the-performance-analyzer-pane
* Dataset Refresh Schedule Keep that to a minimum and as per backend Data changes
* Query Caching - https://PowerBI.microsoft.com/en-us/blog/announcing-query-caching-in-power-bi-premium/
* Data reduction techniques for Import modeling- https://docs.microsoft.com/en-us/power-bi/guidance/import-modeling-data-reduction
* Star schema and the importance for Power BI - https://docs.microsoft.com/en-us/power-bi/guidance/star-schema
* PowerBI Best Practices - Non-Microsoft link - https://sqlserverbi.blog/2019/08/24/power-bi-project-good-and-best-practices/
* Best design practices for reports and visuals - https://docs.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-best-practices
* Best practice rules to improve your model&#8217;s performance | Microsoft Power BI Blog | Microsoft Power BI


Refer below to pointers to make a robust embedded PowerBI solution.
Incremental refresh for datasets in Power BI - Power BI | Microsoft Docs
Could you please try doing XML-A refresh for your dataset?

Below are the ref docs :

https://docs.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-xmla
https://docs.microsoft.com/en-us/power-bi/admin/service-premium-connect-tools#dataset-refresh

We checked the logs and still, we get the memory pressure error from the backend.
We definitely need to optimize the dataset:

https://docs.microsoft.com/en-us/power-bi/guidance/power-bi-optimization#optimizing-the-data-model

Composite model guide: https://docs.microsoft.com/en-us/power-bi/guidance/composite-model-guidance
Import model guide: Data reduction for import: https://docs.microsoft.com/en-us/power-bi/guidance/import-modeling-data-reduction
PowerBI Best Practices - https://docs.microsoft.com/en-us/power-bi/power-bi-reports-performance

