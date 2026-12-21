# Living World testing

[**Report a bug**](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues/new?template=01-bug.yml) · [Suggest a feature](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues/new?template=02-feature.yml) · [All reports](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues)

## Testing dashboard

| Queue | What to do |
| --- | --- |
| [Open bugs](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Abug) | Search before filing. Add evidence to an existing report if it matches. |
| [Critical bugs](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Abug+Critical+in%3Abody) | Stop testing anything that could corrupt a save. Alert the owner immediately. |
| [Ready to retest](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+%22%5BRetest%5D%22+in%3Atitle) | Repeat the original steps on the specified build. Comment with the build and result. |
| [Feature requests](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) | Review separately from defects. |
| [Closed reports](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aclosed) | Reopen if the same problem returns. |

## How to test

1. Record the actual build you launched. Start with V10.10 if installed. File one issue per problem.
2. Use `::loc` if available. On Windows, press **Win + Shift + S** and paste the cropped screenshot into the evidence box with **Ctrl + V**. Wait for upload to finish. Hide private chat, names and personal information. Never attach credentials or full saves.
3. Keep discussion on the issue. For a fix, add the build and prefix the title with **[Retest]**. Close after a passing retest. If it fails, add the latest evidence and keep it open.

Weekly review covers new reports, updated comments, unresolved critical issues, likely duplicates and fixes awaiting verification. Keep source, server files and saves out of this repository.
