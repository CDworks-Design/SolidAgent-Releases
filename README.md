# SolidAgent for SOLIDWORKS

[Download the latest Windows release](https://github.com/CDworks-Design/SolidAgent-Releases/releases/latest)

CDworks publishes the SolidAgent Windows x64 installer and its signed update manifest here. The installer supports SOLIDWORKS 2025, 2026 and 2027. The ZIP on GitHub labeled **Source code** contains this repository's release information. Use the **Setup.exe** asset to install SolidAgent.

## Install

1. Save your work and close SOLIDWORKS and SolidAgent.
2. Download the latest versioned **Setup.exe** from the release assets. Compare its SHA-256 with the value in the release notes.
3. Run setup as your usual Windows user. Confirm the detected SOLIDWORKS version and folder. Windows may request administrator approval to register the optional docked task pane.
4. Start SOLIDWORKS and open SolidAgent Connect for the matching year. Test the connection, then open the pane or companion.

Setup requires a licensed local SOLIDWORKS installation, .NET Framework 4.8, internet access and at least 2.5 GB of free space. The Windows installer is not Authenticode-signed. The updater verifies a separate signed release manifest. Chat requires an account with Codex access. Chat requests and tool output may contain CAD data. Use only data you are authorized to share.

## Drawing workflows in 0.27.0

Open **Workflows** (**Flows** in a narrow pane) in SolidAgent Chat or the companion. Direct workflows run locally without an AI request. Choose **Preview**, check the source and configuration, the options and the actual views in **Review**, then choose **Run once** or **Deny**. Each approval expires after two minutes. The workflow leaves the drawing open and unsaved.

- **Start with a part.** Save and rebuild the part, clear selections and set a default drawing template. **Quick drawing** requests overall and pattern dimensions with automatic paper and front orientation. It skips the hole table and extra sheets by default. **Standard drawing** and **Hole layout** provide other starting points. Adjust dimensions, section, detail, ordinate, callout and auxiliary options before previewing.
- **Start with a drawing.** Choose **Marked model dimensions** to import Model Items. Use the broader import only after reviewing whether unmarked dimensions belong. Baseline, ordinate and chain use SOLIDWORKS automatic dimensioning. Choose all eligible views or specific directions. Only empty, visible, unrotated principal views on the active sheet are eligible. Use resolved views of a single part and configuration. Use individual tools for other views.
- **Record and reuse.** Successful supported chat operations and preset runs can populate **Recorded** in the current session. Select the strategy, review its scope, enter a name and choose **Save as**. A single-view chat import captures its method. Choose the directions to which it should apply before reuse. The next model receives a new plan. Names, options and aggregate statistics stay in the protected Windows profile. Old selections, model paths, dimension values, tolerances, macros and approvals are excluded from the recorded options.
- **Learn from results.** With history enabled, running a saved workflow updates its completion and failure counts. **Helpful** and **Improve** influence the order of matching saved workflows. Faster tool time breaks ties. **Timing** separates approval waits from tool execution. Choose **Forget** to remove the saved strategy and its statistics.

The pane uses inspection, planning and execution with a built-in audit. Review omissions, dimension placement, duplicates and manufacturing requirements independently. If a workflow stops after a partial change, inspect the drawing before deciding how to proceed. It never retries an uncertain edit or publishes files.

## Memory, feedback and timing in 0.26.0

- **Memory** lets you add, edit, disable or forget preferences. Choose All or match the document type active when you send a message. Type `/remember Prefer ordinate dimensions for hole grids` in the pane to open a local review. Choose **Save preference** to confirm.
- **Helpful** and **Improve** rate the latest reply. Click the same rating to clear it. **Learn** asks chat to draft a reusable preference from the conversation without calling CAD tools. After **Improve**, Learn opens a blank correction for you to write. Review the wording and scope before saving. A rating by itself never changes future CAD behavior.
- **Timing** shows the latest turn. **Memory → Timing history** shows recent runs. Compare tool execution, approval waits, and chat plus other time. Tool times include the trip through the local gateway. A completed turn can contain failed calls. Check the results before accepting a drawing.

The pane and companion share up to 20 preferences across SOLIDWORKS versions under the current Windows user. Enabled, matching notes are sent to OpenAI with each request. Changes apply from the next turn. Start a new chat to drop earlier context. Use only preferences you are authorized to share. Preferences never grant permission to change CAD or save files.

The last 50 turns and ratings are kept by default. History records timing, document type, version, status and tool counts by name. It excludes prompts, replies, model data, file names and tool arguments. Clear history or switch off retention in Memory. The local store uses Windows user-level data protection and survives upgrades and uninstall.

## Update through the chat pane

In SolidAgent 0.25.2 or later, open **Updates** from the pane or Connect. Choose **Use GitHub** to restore the official source if a local folder or custom server was previously selected. Choose **Check now** and then **Install on exit** when an update is offered. To opt into future updates, enable **Check at startup and install signed releases on exit** and choose **Save**. Configure each installed SOLIDWORKS year separately.

```text
https://github.com/CDworks-Design/SolidAgent-Releases/releases/latest/download
```

SolidAgent reads [SolidAgent.stable](https://github.com/CDworks-Design/SolidAgent-Releases/releases/latest/download/SolidAgent.stable), verifies its signature and fetches the matching versioned setup from that release. It checks the file size, SHA-256 and executable version before starting setup. Save work and close SOLIDWORKS and the companion normally. Close any external MCP clients still using the CAD bridge. The updater never force-closes a CAD session.

### Upgrading from 0.25.0 or 0.25.1

These versions cannot follow GitHub's download redirects. Run the new installer once, or extract the two files from the **UpdateFeed.zip** asset in [v0.25.2](https://github.com/CDworks-Design/SolidAgent-Releases/releases/tag/v0.25.2) to the same folder. Choose that folder under **Updates → Browse**, check for updates and install on exit. When the new version opens, choose **Use GitHub** and **Save**.

A local or company HTTPS feed remains supported. Keep the versioned installer and the original signed manifest together, and serve direct HTTPS responses without redirects.
