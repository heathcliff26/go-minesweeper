# Changelog

Version v0.12.3
--------------------
Released: 2026-12-13

🐛 Bug Fixes:
- *(deps)* Update gomod

⚙️ Miscellaneous Tasks:
- Synced file(s) with heathcliff26/ci
- *(builder)* Update image go-fyne-ci to v202612101807

Version v0.12.2
--------------------
Released: 2026-11-13

🐛 Bug Fixes:
- Add library dependencies to rpm
- *(deps)* Update go.yaml.in/yaml to v4
- *(deps)* Update gomod

🚜 Refactor:
- [**breaking**] Use os.UserConfigDir function

⚙️ Miscellaneous Tasks:
- Synced file(s) with heathcliff26/ci
- Synced file(s) with heathcliff26/ci
- *(ci)* Remove gemfury job
- *(builder)* Update image go-fyne-ci to v202611121610
- *(release)* Update changelog for v0.12.2

Version v0.12.1
--------------------
Released: 2026-10-15

🐛 Bug Fixes:
- *(android)* Initialize translations when creating app

⚙️ Miscellaneous Tasks:
- *(release)* Update changelog for v0.12.0
- Synced file(s) with heathcliff26/ci
- *(release)* Update changelog for v0.12.1

Version v0.12.0
--------------------
Released: 2026-10-13

🚀 Features:
- Use goreleaser to build rpm package
- Add german translation

🐛 Bug Fixes:
- Ensure version information fits into dialog
- *(deps)* Update gomod

⚙️ Miscellaneous Tasks:
- Add new changelog workflow
- Enforce conventional commits
- Dynamically inject version from git
- *(builder)* Update image ghcr.io/heathcliff26/go-fyne-ci to v202610090432

Version v0.11.0
--------------------
Released: 2026-09-27

🚀 Features:
- *(container)* [**breaking**] Update image ghcr.io/heathcliff26/go-fyne-ci to v202609060502
- *(container)* [**breaking**] Update image ghcr.io/heathcliff26/go-fyne-ci to v202609171725
- *(container)* [**breaking**] Update image ghcr.io/heathcliff26/go-fyne-ci to v202609241228

💼 Other:
- Fix coverprofiles permissions
- Allow window resizing
- Use grid header to calculate min size
- Do not upload gosec on release
- Adapt border color to new fyne design
- Build and release android artifacts
- Add android installation instructions
- Fix error about settings on startup
- Save preferences via app lifecycle
- Add adaptive icon
- Update adaptive icon
- Disable save/load options
- Fix release workflow missing secrets inheritance

Version v0.10.0
--------------------
Released: 2026-08-27

🚀 Features:
- *(container)* [**breaking**] Update image ghcr.io/heathcliff26/go-fyne-ci to v202608201646
- *(container)* [**breaking**] Update image ghcr.io/heathcliff26/go-fyne-ci to v202608261637
- *(container)* [**breaking**] Update image ghcr.io/heathcliff26/go-fyne-ci to v202608261947

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- Switch to containerized script
- Use synctest and reduce time usage
- *(deps)* Bump golang.org/x/net from 0.50.0 to 0.55.0
- *(deps)* Bump golang.org/x/image from 0.38.0 to 0.41.0

Version v0.9.13
--------------------
Released: 2026-06-13

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- Move renovate and Link Check to tekton
- Remove obsolete Renovate status badge

Version v0.9.12
--------------------
Released: 2026-06-01

🐛 Bug Fixes:
- *(deps)* Update gomod

Version v0.9.11
--------------------
Released: 2026-05-10

🐛 Bug Fixes:
- *(deps)* Update module github.com/heathcliff26/godialog to v0.1.12

Version v0.9.10
--------------------
Released: 2026-05-01

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- *(deps)* Bump golang.org/x/image from 0.24.0 to 0.38.0

Version v0.9.9
--------------------
Released: 2026-02-28

🐛 Bug Fixes:
- *(deps)* Update gomod

Version v0.9.8
--------------------
Released: 2026-02-12

💼 Other:
- Added NewGameSolvableWithIterations
- Add more debug output for autosolve cleanup

Version v0.9.7
--------------------
Released: 2026-02-01

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- Small fixes
- Use go.yaml.in/yaml/v3 for YAML parsing
- Remove unneeded prepare step in renovate workflow

Version v0.9.6
--------------------
Released: 2026-01-01

🐛 Bug Fixes:
- *(deps)* Update module github.com/heathcliff26/godialog to v0.1.8

Version v0.9.5
--------------------
Released: 2025-12-01

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- Enable signing artifacts in release workflow
- Consolidate targets after F41 moved to go1.24

Version v0.9.4
--------------------
Released: 2025-11-01

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- Add Fedora 43 and Rawhide targets
- Fix panic when running solver without game

Version v0.9.3
--------------------
Released: 2025-09-30

🐛 Bug Fixes:
- *(deps)* Update gomod

💼 Other:
- Add commit when archiving git

Version v0.9.2
--------------------
Released: 2025-08-01

🐛 Bug Fixes:
- *(deps)* Update module sigs.k8s.io/yaml to v1.5.0
- *(deps)* Update gomod

💼 Other:
- Additionally force-reload icons
- Validate metainfo with appstream instead of via flatpak
- Change license to Apache-2.0
- Fully install app on system
- Don't build for rawhide

Version v0.9.1
--------------------
Released: 2025-06-01

🐛 Bug Fixes:
- *(deps)* Update module github.com/heathcliff26/godialog to v0.1.1

💼 Other:
- Change file filters to array to enable deterministic orders
- Use godialog for the save load/save dialogs
- Increase timeout to 7min
- Increase timeout for waiting on test conditions
- Speed up unit test by not testing all difficulties with NewGameSolvable

Version v0.9.0
--------------------
Released: 2025-05-08

🧪 Testing:
- Improve flaky timer tests

💼 Other:
- Fix potential error when saving a game
- Remove empty file generated by fyne save file dialog
- Implement os native file dialog for linux using dbus
- Implement windows native file dialogs

Version v0.8.1
--------------------
Released: 2025-05-04

🧪 Testing:
- Replace assert with require for better error handling in tests
- Add more performance testcases

💼 Other:
- Add help function
- Add gosec to improve code quality
- Move target description to above them
- Speedup total CI time by running builds sooner
- Add missing permission to release job
- Move solver into separate struct
- Move game state check and solver update into helper functions
- Fix autosolve not stopping when reseting game

Version v0.8.0
--------------------
Released: 2025-04-13

💼 Other:
- Update to fyne v2.6

Version v0.7.2
--------------------
Released: 2025-04-01

🐛 Bug Fixes:
- *(deps)* Update module fyne.io/fyne/v2 to v2.5.5

Version v0.7.1
--------------------
Released: 2025-02-26

💼 Other:
- Fix broken image link
- Fix tile not updating when theme variant changes
- Raise required go version to 1.24
- Replace abandoned yaml package with kubernetes version

Version v0.7.0
--------------------
Released: 2025-02-15

💼 Other:
- Make default color dependent on theme
- Update screenshots to add light theme

Version v0.6.1
--------------------
Released: 2025-02-01

🐛 Bug Fixes:
- *(deps)* Update module fyne.io/fyne/v2 to v2.5.3
- *(deps)* Update module fyne.io/fyne/v2 to v2.5.4

💼 Other:
- Add fmt and validate commands
- Add validate step to ci job
- Upload coverprofile to coveralls
- Add coverpkg flag
- Fix missing changes for coveralls
- Fix missing explicit permissions for workflow runs

Version v0.6.0
--------------------
Released: 2024-12-15

⚙️ Miscellaneous Tasks:
- Run unit-tests on windows and linux

💼 Other:
- Add clean command
- Replace icon completely with new design
- Fix flathub quality checks
- Add static folders for save files
- Add automatic saving of selected options between sessions
- Change default options
- Fix wrong settings path
- Update dependencies

Version v0.5.6
--------------------
Released: 2024-12-12

🐛 Bug Fixes:
- *(deps)* Update module github.com/stretchr/testify to v1.10.0

💼 Other:
- Add screenshots
- Delete cover.out after generating page

Version v0.5.5
--------------------
Released: 2024-11-01

🐛 Bug Fixes:
- *(deps)* Update module fyne.io/fyne/v2 to v2.5.1
- *(deps)* Update module fyne.io/fyne/v2 to v2.5.2

Version v0.5.4
--------------------
Released: 2024-08-01

🐛 Bug Fixes:
- *(deps)* Update module fyne.io/fyne/v2 to v2.5.0

💼 Other:
- Move all workflows to CI repository

Version v0.5.3
--------------------
Released: 2024-07-14

🐛 Bug Fixes:
- *(github-action)* Update actions/create-github-app-token action to v1.10.2
- *(github-action)* Update actions/create-github-app-token action to v1.10.3
- *(github-action)* Update actions/download-artifact action to v4.1.8
- *(github-action)* Update actions/upload-artifact action to v4.3.4
- *(github-action)* Update actions/setup-go action to v5.0.2

💼 Other:
- Run Renovate less frequently

Version v0.5.2
--------------------
Released: 2024-06-23

💼 Other:
- Fix mines flagged on finished game
- Change default game creation algorithm
- Display tiles flagged via assisted mode with separate colored flags
- Do not allow flags set via assisted mode to be manually removed

Version v0.5.1
--------------------
Released: 2024-06-15

💼 Other:
- Fix mines not being flagged when no safe positions found

Version v0.5.0
--------------------
Released: 2024-06-14

🐛 Bug Fixes:
- *(github-action)* Update actions/create-github-app-token action to v1.10.1
- *(github-action)* Update actions/checkout action to v4.1.7

💼 Other:
- Abort operation immediately if game stops during autosolve
- Fix frozen grid after running autosolve on unstarted game
- Do not show dialogue on successfull autosolve
- Flag mines while checking fields

Version v0.4.2
--------------------
Released: 2024-06-04

💼 Other:
- Fix delay when running multiple autosolve after another

Version v0.4.1
--------------------
Released: 2024-05-30

💼 Other:
- Use make in scripts instead of full command
- Reduce timeout to 5min
- Improve unit-test coverage
- Fix panic when asking for hint on game loaded from a savegame
- Set log level to error for unit-tests
- Enable tests to run in parallel
- Drop unnecessary line of code in TestUpdateFromStatus
- Make update function private
- Make grid concurrency safe
- Make processing of user input parallel where possible

Version v0.4.0
--------------------
Released: 2024-05-26

💼 Other:
- Make status concurrency safe
- Expand TestUpdateFromStatus to check that all fields are updated
- Speed up grid update by processing chunks in parallel
- Ensure a single timer is only running once
- Open file dialogs in their own windows to enable scaling
- Add flags for enabling more verbose output to log
- Bump retention of artifacts to 14 days
- Always run with timeout of 10min
- Add option to autosolve the current game
- Fix status persisting after call to Replay()

Version v0.3.1
--------------------
Released: 2024-05-24

💼 Other:
- Make gameOver and gameWon private
- Add comments to functions

Version v0.3.0
--------------------
Released: 2024-05-20

🐛 Bug Fixes:
- *(github-action)* Update actions/checkout action to v4.1.5
- *(github-action)* Update actions/checkout action to v4.1.6

💼 Other:
- Change color for successfully flagged mines on game end
- Add test for nil pointer on updateFromStatus
- Only create new status when needed
- Add more tests for status
- Fix flake in TestDoubleTapped/Checked
- Add option to choose game creation algorithm
- Implement option to receive a hint for a single tile

Version v0.2.4
--------------------
Released: 2024-05-05

🚀 Features:
- *(github-action)* Update actions/create-github-app-token action to v1.10.0

🐛 Bug Fixes:
- *(github-action)* Update actions/checkout action to v4.1.4
- *(github-action)* Update actions/upload-artifact action to v4.3.3
- *(github-action)* Update actions/download-artifact action to v4.1.7
- *(github-action)* Update actions/setup-go action to v5.0.1

Version v0.2.3
--------------------
Released: 2024-04-20

🚀 Features:
- *(github-action)* Update actions/create-github-app-token action to v1.9.0

🐛 Bug Fixes:
- *(deps)* Update module fyne.io/fyne/v2 to v2.4.4
- *(github-action)* Update actions/create-github-app-token action to v1.8.1
- *(github-action)* Update actions/cache action to v4.0.1
- *(github-action)* Update actions/download-artifact action to v4.1.3
- *(deps)* Update module github.com/stretchr/testify to v1.9.0
- *(github-action)* Update actions/create-github-app-token action to v1.8.2
- *(github-action)* Update actions/download-artifact action to v4.1.4
- *(github-action)* Update actions/cache action to v4.0.2
- *(github-action)* Update actions/create-github-app-token action to v1.9.1
- *(github-action)* Update actions/create-github-app-token action to v1.9.3
- *(github-action)* Update stefanzweifel/git-auto-commit-action action to v5.0.1
- *(github-action)* Update actions/upload-artifact action to v4.3.2
- *(github-action)* Update actions/download-artifact action to v4.1.5
- *(deps)* Update module fyne.io/fyne/v2 to v2.4.5

Version v0.2.2
--------------------
Released: 2024-02-09

🚀 Features:
- *(github-action)* Update actions/create-github-app-token action to v1.8.0
- *(github-action)* Update ncipollo/release-action action to v1.14.0

🐛 Bug Fixes:
- *(github-action)* Update actions/download-artifact action to v4.1.2
- *(github-action)* Update actions/upload-artifact action to v4.3.1

💼 Other:
- Switch gh actions automerge type to pr
- Mount cache into go-fyne-ci container to speed up operations

Version v0.2.0
--------------------
Released: 2024-02-04

💼 Other:
- Add target for updating dependencies

Version v0.1.3
--------------------
Released: 2024-02-02

💼 Other:
- Do not use automergeBranch

Version v0.1.1
--------------------
Released: 2024-01-28

🚀 Features:
- *(github-action)* Update actions/upload-artifact action to v4.3.0
- *(github-action)* Update actions/create-github-app-token action to v1.7.0

💼 Other:
- Fix go coverprofile report workflow
- Add test for game victory condition
- Change automerge type to PR
- Add tests for tile and grid, add missing scenarios for app and counter

Version v0.1.0
--------------------
Released: 2024-01-23

