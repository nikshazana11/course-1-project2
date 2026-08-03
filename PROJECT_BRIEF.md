A researcher has an approved tabular dataset that is too large and irregular to understand by reading rows. They need a local browser-based tool that uses Python to reveal important statistical facts without requiring them to write Python.

The tool must validate the declared data, show record counts, missingness, useful summaries and visual relationships, and keep the source and limitations visible. A failed validation must look like a failure, not a valid empty report.

The first dataset is introduced later. Dataset-specific fields must remain in one replaceable profile rather than being scattered through the application.

Additional guidance for clarifying questions:

1. Data file types and sources
   - Suggested idea: start with CSV files from a local folder.
   - A later step could add Excel support if needed.

2. Required columns and valid values
   - Suggested idea: require at least one identifier column, one numeric column, and one categorical or date column.
   - Treat blank values as missing unless the column is explicitly optional.
   - Flag obvious data issues such as text in a numeric field or impossible dates.

3. Most important summaries
   - Suggested idea: prioritize row counts, missing values, averages, ranges, and a few clear outliers.
   - A simple first report can focus on the most common descriptive statistics.

4. Visual relationships to explore
   - Suggested idea: include a distribution view for numeric variables.
   - Add simple comparisons between a numeric variable and a category.
   - Include a scatter plot for two numeric variables when appropriate.

5. Behavior when validation fails
   - Suggested idea: make failure very visible and do not present the report as if it succeeded.
   - Include a short list of the specific issues found.

6. Dataset size expectations
   - Suggested idea: assume small to medium local files first, such as thousands of rows.
   - Reliability and clarity should come before handling very large datasets.

7. Recovery after interruption
   - Suggested idea: preserve the last completed result so the user can reopen it.
   - If a run fails midway, show what completed and allow the user to retry without losing earlier output.

8. Audience and technical level
   - Suggested idea: assume the user is comfortable with data but not with programming.
   - Use plain-language labels and short explanations rather than technical jargon.

 