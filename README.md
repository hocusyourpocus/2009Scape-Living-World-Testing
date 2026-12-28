# Living World Testing

Public tracker for Living World gameplay, launcher, installer and client feedback.

[**Report a bug**](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues/new?template=01-bug.yml) · [**Suggest a feature**](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues/new?template=02-feature.yml) · [All reports](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues) · [Main project and downloads](https://github.com/hocusyourpocus/2009Scape-Living-World)

## Current build: 12.12 · Launcher 0.2.10 · Cognitive Bots 1.8

[Windows installer](https://github.com/hocusyourpocus/2009Scape-Living-World/releases/download/lw-game-12.10/Living-World-Setup-0.2.10-x64.exe) · [12.12 release notes](https://github.com/hocusyourpocus/2009Scape-Living-World/releases/tag/lw-game-12.12) · [Complete command guide](https://github.com/hocusyourpocus/2009Scape-Living-World/blob/main/docs/COMMANDS.md)

The installer comes from the 12.10 release. It downloads the game on first use, then offers the 12.12 update. If you play 12.11, please update. It can lose character progress after a quick logout on Windows.

There is no Testing build newer than Stable right now, so please test on 12.12 Stable. [Testing 2](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/releases/tag/lw-12.9-v4-r3-testing-2) is V12.9 and stays available for older Testing copies. When a new Testing build appears, close the game, back up, save the **Testing** channel in **Updates** and use **Clone for Testing**.

Report the game and launcher versions, channel, location, expected and observed results. These need testing by people most:

- The 25 quests added in 12.10 and 12.11. They passed automatic play-throughs only.
- Whole-dungeon maps, including the Surface button.
- Pauses and loading time in large worlds. Include the active count and target shown by `::worldbots`.
- 100% and 150% Windows scaling, physical 720p fullscreen and long bot journeys.

## Set the world bot count

1. With the game stopped, select your private world in **Single Player** and open **World Settings**. Check **enable bots**. For an ordinary local character, also check **i want to cheat**. This grants access to other administrator commands, so use it only in a private offline world.
2. Set **Legacy adventure bot cap** at least as high as the count you want. New worlds default to 100. Choose **Save world settings**, then start the game.
3. Type `::worldbots 50` in chat and press **Enter**. Replace 50 with your target. After the world finishes loading, use `::worldbots` to see the saved target and the current count.

The command accepts 0–1800. The launcher cap accepts 0–500. The lower limit applies. Minigame participants count toward the same population. Schedules affect arrivals, and lowering the target lets current sessions finish. Use `::worldbots 0` to stop new arrivals. You can turn **i want to cheat** back off after the change saves.

[Command list with syntax and permissions](https://github.com/hocusyourpocus/2009Scape-Living-World/blob/main/docs/COMMANDS.md)

## Testing dashboard

| Queue | What to do |
| --- | --- |
| [Open bugs](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Abug) | Search before filing. Add evidence to an existing report if it matches. |
| [Critical bugs](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Abug+Critical+in%3Abody) | Stop testing anything that could corrupt a save. Alert the maintainer promptly. |
| [Ready to retest](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+%22%5BRetest%5D%22+in%3Atitle) | Repeat the original steps on the specified build. Comment with the build and result. |
| [Feature requests](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) | Record improvements separately from defects. |
| [Closed reports](https://github.com/hocusyourpocus/2009Scape-Living-World-Testing/issues?q=is%3Aissue+is%3Aclosed) | Refer to the original report if the problem returns. |

## Report from the game

Living World includes a Report Bug control on the welcome screen and in the single-player chat bar.

1. Select Report Bug and optionally enable Game screenshot or Diagnostic log. Inspect the preview.
2. Open the GitHub form and sign in. Record the actual game version and launcher version.
3. Add the approved files from the local report folder to Screenshots and notes. Wait for attachments to finish uploading.
4. Check the description and submit the issue.

Every report and attachment is public. Attachments can become accessible as soon as they are uploaded. Do not include real-world identities, passwords, private chat, addresses, full saves or raw logs. The launcher prepares optional evidence locally and does not submit it automatically.

For manual reports, use the bug form above. Record the affected location or menu and the steps to reproduce, expected outcome, actual outcome and frequency. Use `::loc` if available. A cropped screenshot is optional.

## Testing builds

- Download the Windows installer from the [12.10 release](https://github.com/hocusyourpocus/2009Scape-Living-World/releases/tag/lw-game-12.10). Later game updates install through the launcher. You only need the EXE.
- This repository can also host eligible signed Testing prereleases.
- Back up your world and test preview builds in a separate copy.
- Keep discussion on the original issue. For a fix, reference its build and use the existing `[Retest]` title convention. Close it only after a passing retest. If it fails, report the latest result on the issue.

Weekly review continues to cover new reports, updated comments, unresolved critical issues, likely duplicates and fixes awaiting verification.

The main project maintains the [installation guide](https://github.com/hocusyourpocus/2009Scape-Living-World/blob/main/docs/INSTALLATION.md) and [release preparation guide](https://github.com/hocusyourpocus/2009Scape-Living-World/blob/main/docs/RELEASING.md). Keep source, server files and private local data out of this tracker.
