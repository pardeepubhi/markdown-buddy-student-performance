scripts/student_analysis.R
# Student Performance Analysis
# BDA400 - Markdown Buddy
# This project uses synthetic (fictional) student data only.
# Run this file from the project root in RStudio.

# 1. Create a reproducible synthetic dataset
set.seed(400)

student_data <- data.frame(
  student_id = sprintf("S%03d", 1:30),
  study_hours = round(runif(30, min = 1, max = 15), 1),
  attendance_pct = round(runif(30, min = 60, max = 100), 1),
  score = round(runif(30, min = 45, max = 98), 1)
)

# 2. Create a pass/fail indicator (60% is the illustrative pass threshold)
student_data$pass_status <- ifelse(student_data$score >= 60, "Pass", "Needs support")

# 3. Save the synthetic data so the R Markdown report can use it
if (!dir.exists("data")) dir.create("data")
write.csv(student_data, "data/student_performance.csv", row.names = FALSE)

# 4. Calculate descriptive summaries
average_score <- mean(student_data$score)
average_study_hours <- mean(student_data$study_hours)
average_attendance <- mean(student_data$attendance_pct)
pass_rate <- mean(student_data$pass_status == "Pass") * 100

cat("STUDENT PERFORMANCE SUMMARY\n")
cat("---------------------------\n")
cat("Number of students:", nrow(student_data), "\n")
cat("Average score:", round(average_score, 2), "\n")
cat("Average study hours:", round(average_study_hours, 2), "\n")
cat("Average attendance (%):", round(average_attendance, 2), "\n")
cat("Pass rate (%):", round(pass_rate, 2), "\n")

# 5. Explore the relationship between study hours and score
study_score_correlation <- cor(student_data$study_hours, student_data$score)
cat("Correlation (study hours and score):",
    round(study_score_correlation, 3), "\n")

# 6. Save a plot for the report
if (!dir.exists("output")) dir.create("output")
png("output/study_hours_vs_score.png", width = 900, height = 650)
plot(
  student_data$study_hours,
  student_data$score,
  main = "Study Hours and Student Scores (Synthetic Data)",
  xlab = "Study hours",
  ylab = "Score",
  pch = 19
)
abline(lm(score ~ study_hours, data = student_data), lwd = 2)
dev.off()

# 7. Save a simple summary table
summary_table <- data.frame(
  Measure = c("Number of students", "Average score",
              "Average study hours", "Average attendance (%)",
              "Pass rate (%)", "Study-hours/score correlation"),
  Value = c(nrow(student_data), round(average_score, 2),
            round(average_study_hours, 2), round(average_attendance, 2),
            round(pass_rate, 2), round(study_score_correlation, 3))
)
write.csv(summary_table, "output/summary_table.csv", row.names = FALSE)

cat("\nFiles created:\n")
cat("- data/student_performance.csv\n")
cat("- output/study_hours_vs_score.png\n")
cat("- output/summary_table.csv\n")
