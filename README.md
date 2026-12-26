# Living World Testing

Public tracker for Living World gameplay, launcher, installer and client feedback.

[**Report a bug**](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues/new?template=01-bug.yml) · [**Suggest a feature**](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues/new?template=02-feature.yml) · [All reports](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues) · [Main project and downloads](https://github.com/hocusyourpocus/2009Scape-Living-World)

## Testing dashboard

| Queue | What to do |
| --- | --- |
| [Open bugs](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Abug) | Search before filing. Add evidence to an existing report if it matches. |
| [Critical bugs](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Abug+Critical+in%3Abody) | Stop testing anything that could corrupt a save. Alert the maintainer promptly. |
| [Ready to retest](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+%22%5BRetest%5D%22+in%3Atitle) | Repeat the original steps on the specified build. Comment with the build and result. |
| [Feature requests](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) | Record improvements separately from defects. |
| [Closed reports](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aclosed) | Refer to the original report if the problem returns. |

## Report from the game

The Living World 0.2.5 launcher includes a Report Bug control on the welcome screen and in the single-player chat bar.

1. Select Report Bug and optionally enable Game screenshot or Diagnostic log. Inspect the preview.
2. Open the GitHub form and sign in. Record the actual game version and launcher version.
3. Add the approved files from the local report folder to Screenshots and notes. Wait for attachments to finish uploading.
4. Check the description and submit the issue.

Every report and attachment is public. Attachments can become accessible as soon as they are uploaded. Do not include real-world identities, passwords, private chat, addresses, full saves or raw logs. The launcher prepares optional evidence locally and does not submit it automatically.

For manual reports, use the bug form above. Record the affected location or menu and the steps to reproduce, expected outcome, actual outcome and frequency. Use `::loc` if available. A cropped screenshot is optional.

## Testing builds

- The [main Releases page](https://github.com/hocusyourpocus/2009Scape-Living-World/releases) is the home for Stable packages once published.
- This repository can also host eligible signed Testing prereleases. Do not treat a ZIP in the old [patch archive](patches/README.md) as a current installer or signed update.
- Back up your world and test preview builds in a separate copy.
- Keep discussion on the original issue. For a fix, reference its build and use the existing `[Retest]` title convention. Close it only after a passing retest. If it fails, report the latest result on the issue.

Weekly review continues to cover new reports, updated comments, unresolved critical issues, likely duplicates and fixes awaiting verification.

The main project maintains the [installation guide](https://github.com/hocusyourpocus/2009Scape-Living-World/blob/main/docs/INSTALLATION.md) and [release preparation guide](https://github.com/hocusyourpocus/2009Scape-Living-World/blob/main/docs/RELEASING.md). Keep source, server files and private local data out of this tracker.
