Student Performance Analysis
Course: BDA400 – Data Science Tools and Techniques  
Project: Markdown Buddy – Student Performance Analysis
Project overview
This practice project demonstrates how to document a small R analysis using Markdown and R Markdown. It uses entirely synthetic student records; no real student information is included.
Project structure
`scripts/student_analysis.R` — creates synthetic data, calculates descriptive summaries, and saves a plot and summary CSV.
`docs/student_analysis_documentation.Rmd` — a self-contained report with code, a summary table, and a visualization.
`data/` — generated CSV data will be saved here after running the script.
`output/` — generated plot and summary table will be saved here.
Requirements
R (current version recommended)
RStudio Desktop or Posit Cloud
For knitting the report: `rmarkdown` and `knitr` packages
How to run the script
Download and unzip the project folder.
Open the folder as an RStudio Project, or set it as the working directory.
Open `scripts/student_analysis.R`.
Click Source in RStudio. The script creates the synthetic dataset and output files.
How to create the report
In RStudio, install the report packages once by running:
`install.packages(c("rmarkdown", "knitr"))`
Open `docs/student_analysis_documentation.Rmd`.
Click Knit and review the resulting HTML report.
Example code
```r
set.seed(400)
scores <- round(runif(10, min = 45, max = 98), 1)
mean(scores)
```
This short example generates fictional scores and calculates their mean when run in R. Verify the output yourself.
License
This educational practice material is provided for course learning purposes. Confirm the license required by your instructor before publishing or reusing it.
AI assistance disclosure
AI Assistance Declaration: I used ChatGPT (GPT-6, December 14, 2026) to help draft the project structure, explanatory text, and example R code. Prompts used included requests to prepare the BDA400 Markdown Buddy assignment and insert a runnable example script. I must review and run the code, inspect the output, and verify all calculations myself. I am responsible for the accuracy and originality of the final submission.
Verification checklist
[ ] Run the R script in RStudio and confirm that the three output files are created.
[ ] Check that the CSV files open and contain the expected columns.
[ ] Knit the R Markdown file and inspect the report.
[ ] Check Markdown headings, lists, and code fences in the GitHub preview.
[ ] Replace the author placeholder and confirm the exact reflection questions with the assignment sheet.
[ ] Upload the project to the required GitHub repository and verify the public/private setting required by the instructor.
