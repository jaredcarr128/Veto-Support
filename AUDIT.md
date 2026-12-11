# Privacy source audit

Reviewed repository: https://github.com/jaredcarr128/Veto-DM
Commit: a39e3d7834b5109bee6f9e3d59476d707bff8934
Review date: December 10, 2026

All Swift source files, project.pbxproj, and app Info.plist in that commit were read. No AGENTS.md, third-party package lockfile, or privacy manifest was present in the returned recursive tree.

Findings:
- DecisionStore.swift uses UserDefaults for options, saved lists, and the 20 most recent history entries. It supports deleting lists and clearing history.
- NearbyGameService.swift uses MCNearbyServiceAdvertiser, MCNearbyServiceBrowser, and MCSession with encryptionPreference .required. It advertises host name, code, session ID, player count, game and protocol version. Network state is maintained in memory; cleanup happens on leaving/backgrounding.
- NearbyModels.swift defines participant names/UUIDs, choices, game states, and messages; protocol maximumPlayers is 4.
- The app uses Apple frameworks. No app-source URLSession calls, remote HTTP endpoints, advertising SDKs, analytics SDKs, CloudKit or Firebase were found.
- The app's own source does not include a public support/privacy URL or a privacy manifest. Review any required-reason API manifest requirements (including UserDefaults) against the release archive before submission; this was not one of the displayed metadata errors.

Limits: this is a source review, not a runtime network capture or an inspection of the already-uploaded App Store archive. It does not establish rights ownership of bundled graphics or replace the developer's final privacy disclosures.

