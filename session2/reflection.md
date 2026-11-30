\# Session 2 Reflection



\## Q1. How do Issues and pull requests together support change control?



The Issue acts as the change request: issue #1 recorded why the traceability template was needed, what the expected result was, and clear acceptance criteria. The pull request is the controlled path for the actual change, because the work was done on a separate branch (issue-1-traceability-template) and could be reviewed before it reached main. Writing "refs #1" in the commits and "Closes #1" in pull request #2 linked the change back to its reason, and GitHub closed the issue automatically when the pull request was merged. Together they give a complete trail from request, to change, to review, to merge, which is the core idea of change control.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because branch-a and branch-b both started from the same commit, where the line was "Deployment target: TBD", and each branch changed that same line differently (staging and production). When branch-a was merged first, main already had "staging", so Git could not decide automatically whether "production" from branch-b should replace it and stopped for a human to choose. A team can reduce such conflicts by pulling from main often, keeping branches small and short-lived, merging pull requests quickly, and agreeing on who is working on which file. Clear communication through Issues also helps people avoid editing the same lines at the same time.



\## Q3. What would be lost if people merged straight into main without a pull request?



Without a pull request there would be no review step, so mistakes such as the missing Date field in my template would go straight into main without anyone checking them. There would also be no discussion record showing why a change was made or how feedback was handled. The link between the change and its Issue would be lost, which makes the change hard to trace later during maintenance. It also increases the risk of breaking main, because untested or conflicting changes could be merged without any checks.

