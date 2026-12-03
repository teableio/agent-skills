# Feedback Guide

Use `teable feedback` when the user wants to send Teable a bug report, feature request, or usage question. A failed operation alone is not permission to submit feedback.

## Prepare → send → report

1. Describe the problem or requested behavior, including reproduction steps and expected versus actual results for a bug. Keep table data and secrets out unless the user explicitly asks to include them; inspect attachments for sensitive content too.
2. Associate the affected Project when relevant. Attach only evidence needed to understand the issue, not a whole data export by default. Local files are uploaded before submission; if an upload fails, no feedback is sent.
3. Submit once, then interpret the exit status before deciding what to tell the user or whether to retry:

| Result | Decision |
|--------|----------|
| Exit 0 | Sent; report the stored feedback returned by the CLI |
| Exit 1 | Not sent; fix the reported problem before retrying |
| Exit 2 / `OUTCOME_UNKNOWN` | It may have been sent. Tell the user the outcome is unknown; **do not send again** |

Do not put feedback submission in an automatic retry loop or report an unknown outcome as a definite failure.
