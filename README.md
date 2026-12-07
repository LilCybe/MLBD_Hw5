# Codex: A Short R Tutorial

Use Codex to summarize a small numeric dataset containing a missing value.

**1. Setup.** Install the [OpenAI desktop app](https://learn.chatgpt.com/docs/app), sign in with a ChatGPT account, select Codex, and open a project folder. Install [R](https://cran.r-project.org/). No API key or additional R packages are needed.

**2. Give a specific prompt.** Paste this into Codex:

> Write base R code for the values 4, 6, NA, 8, and 12. Calculate the number of nonmissing values, mean, and median. Exclude NA from the calculations and explain how the code handles it. Keep the code simple.

**3. Run the code.** This checked implementation reproduces the example:

```r
values <- c(4, 6, NA, 8, 12)
# Count observed values and exclude NA when calculating summaries.
data.frame(
  n = sum(!is.na(values)),
  mean = mean(values, na.rm = TRUE),
  median = median(values, na.rm = TRUE)
)
```

Expected output:

| n | mean | median |
| ---: | ---: | ---: |
| 4 | 7.5 | 7 |

**4. Verify and follow up.** Check the mean: `(4 + 6 + 8 + 12) / 4 = 7.5`. The median is `(6 + 8) / 2 = 7`. Ask Codex: "What happens without na.rm = TRUE?" Both functions return `NA` because the input contains a missing value.

**Tips.** State the task precisely, run the code, and check the output yourself. Excluding missing values is not always appropriate for real analyses. Save prompts and versions, and never share confidential data or API keys. Tested with R 4.5.2.

**References:** [Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) | [Permissions and security](https://learn.chatgpt.com/docs/agent-approvals-security).
