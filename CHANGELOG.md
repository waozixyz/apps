# Changelog

## [Unreleased]

- Share Kryon’s checked TypeScript project-host support with app consumers.

- Align the checked toolchain with Kryon’s clipboard lifetime fix.

- Pin Ziran 19eb85df and express launcher callback, indexed card and download-pointer contracts in typed UI callers.

- Pin Ziran 0.10.7 (`f8e7d9c8`) for reproducible TSX controller bundles.

- Use the shared Kryon package with the Android download registration export.

- Pin Ziran a8a04f96 and Kryon 34e7b715.

- Pin Ziran 0.10.2, Kryon and the shared Mesh dependencies.
- Initialize native UI records and write imported state through checked references.

- Pin Apps to Kryon b0636e491 with the deterministic AVIF pin.

- Share Ziran 52aa4063 and Kryon 5a08a314 with TSX application consumers
  and native hosts through the ordinary locked package graph.

- Use Kryon's published Android frame readiness, portable audio and asset fixes.

- Pin Ziran f065682d and Kryon 55a24a22 so shared controllers and native hosts resolve the final TSX widget graph.

- Use the published Kryon shader pinning fix for native Go rendering.

- Share the published Ziran stream and Kryon tray fixes for native C and Go applications.

- Use published Mesh Client callbacks through the shared Kryon dependency graph.

- Pin Kryon 71a62c5a with Ziran bbaac5e4 so shared controllers and native hosts resolve the final TSX widget graph.

- Accept a node game's declared `oldest_host_api` and validate its integer range
  against the required host interface before starting the verified bundle.

- Share the published GPU image lifecycle with native and WebGL2 hosts.

- Use the published native TSX compiler and GPU-resident Kryon image lifecycle
  through one locked widget graph for the controller and application hosts.

- Align the normal published graph to Ziran ef3f600d, Kryon 04a6d240 and Mesh Client 57ea3dc3; keep the existing default Mesh behavior.

- Align the published compiler (ef3f600d) and Kryon (6dd57498) pins so TSX consumers resolve one shared widget and Session type graph.

- Author the shared controller, launcher, connection consent, Home strip and game HUD with typed Kryon components and scoped modal and scroll content. Import screens directly from `apps/tsx/launcher`, `apps/tsx/connection` and `apps/tsx/game_hud`; the native model modules no longer export screen wrappers.

- Resolve the shared controller entry from the selected compiler graph so consumer builds use dependency aliases instead of lock identities.

- Align the published compiler (fe57aa00), Kryon (289f3dab), Mesh Client (84ce5193) and Crypto (b650c144) graph so locked controller and native host builds use the same checked types.

- Build the shared controller with published Ziran edd7f35a and its current ZX 29 program format.

- Pin Ziran ba28d7c0 and Kryon 6a41ba74 so applications share the fixed GPU skinning, native entry, web scene compilation and hosted package naming paths.

- Build with Ziran 8133bd41 and Kryon d97c19e8, the Kryon source Breeze, Apps, Entity, Plot, Game2D and CSS share.
- Use Mesh release APIs and package imports without changing signed release messages or cached catalog formats.

- Offer each host only node releases it can run: the publisher checks each payload's ZX revision against the ledger, the remote catalog names its revision and oldest host interface, and the node's history keeps the newest release of every format, ZX revision and interface. Publish an optional signed WebAssembly variant of a node app for web hosts.

- Validate signed package sizes against checked integer ranges instead of a universal 64 MiB limit, and verify public payloads incrementally without weakening signatures or exact digests.

- Run add-ons on Ziran's one-format ZX: an add-on imports its base's modules and carries that code in its own bundle. `shared_code` and code-library loading are removed, and catalogs that name `shared_code` are rejected. Dependencies remain for resource links and shared records, and a running base's verified bundle is still leased once. Build with Ziran 0.5.0 and Kryon cc731751.

- Accept AVIF artwork in verified app icons, previews and covers.

- Use the current Kryon widget catalog in the shared host and game HUD.

- Build with Ziran 0e91eb43 (program format 62) and Kryon 99c934a0 (staged swipes, correction caret and image sizing); hosts on host_api 43 load the new controller.

- Expose exact retained bundle ownership and restore verified disk-cached children only when opened, so hosts can bound resident package memory safely.

- Show console covers on a drawn scenic pattern in both orientations, without game art behind the covers.
- Select a neighbouring console cover with a click or tap; activating the selected cover downloads it in place with a progress bar.
- Show the shared artwork title with Play for covers whose action is "title".

- Add nonmodal console launch progress and host Home navigation that preserves guest saves.

- Add an artwork-led console library with orientation-specific covers and a shared painted Dew/Profile HUD.
- Open verified editor add-ons from their games, retaining save identities, normal install consent and bounded shared-library ownership.
