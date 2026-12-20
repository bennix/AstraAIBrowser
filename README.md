# Astra AI Browser

> **License:** Original code authored by bennix: **MITNC-1.0**.
> Upstream and third-party material retain their original terms and notices.
> See [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md) for the current licensing scope.


**A native AI browser for macOS.** Astra combines an AppKit-based Mac interface,
a Chromium browsing engine, and an integrated AI workspace.

[Download Astra 1.0 (build 113)](https://github.com/bennix/AstraAIBrowser/releases/download/v1.0.113/Astra-Browser-build113.dmg)
· [Product page](https://bennix.github.io/AstraAIBrowser/)
· [Release notes](https://github.com/bennix/AstraAIBrowser/releases/tag/v1.0.113)

The current release is built for Apple Silicon, signed with an Apple Developer ID,
and accepted by Apple's notarization service. Build 113 is a manual download;
the signed automatic-update feed currently remains at Build 106.

## Highlights

- Chromium 156.0.8078.48 with matching CEF headers and helper processes.
- YouTube and Google account pages stay in Chromium during media failures, preserving their browser session. Web language order follows General settings after restart. YouTube prefers explicitly identifiable original audio and retains subsequent manual track choices.

- Browse every discovered media URL in a scrollable list with a compact summary, selectable full address, Copy URL and Download actions.
- Download HLS with quality and time-range selection, concurrent fragment requests, retry of missing fragments and ordered merging. Live streams support manual and timed stopping.
- View download progress and speed, expand or collapse the downloads panel, and revisit completed downloads after restarting. Media tools are bundled with the app.

- Runs CEF's native macOS event loop as the single owner of browser and AppKit events, keeping address entry and tab switching responsive while retaining saved-login selection. The application-menu Quit command and Command-Q both close through the orderly asynchronous CEF shutdown path. Keeps Chromium's built-in password store separate from Astra's Touch ID Keychain store.
- Adds indexed page actions through a configurable ZenMux policy model. The policy selects visible controls for clicks, typing targets, selections, and scrolling, while the default chat model supplies field text without exposing passwords or verification data.
- Validates newly configured ZenMux models against the provider catalog and enables image, PDF, and reasoning controls only when the selected model supports them. Gemini-family model IDs, including Gemini 3.8 Flash, use multimodal image input.
- Restores selection translation, word lookup, and vocabulary-book actions in WebKit compatibility pages such as BBC.
- Fixes ZenMux HTTP 400 errors in immersive translation and vocabulary lookup by omitting tool configuration from text-only requests.
- Native macOS interface with tabs, spaces, profiles, downloads, and keyboard-first navigation.
- Chromium 156 compatibility through the embedded CEF runtime.
- Legacy `chrome://memory` and `phi://memory` links open Astra's local AI memory instead of Chromium's removed WebUI.
- Local AI memory uses an account-scoped SQLite vector index, renders Markdown tables and LaTeX locally, exports one or several selected entries as Markdown files, remembers completed user/AI turns, and summarizes expired conversation memory before removing its source records.
- Browsing history stays in each persistent Chromium profile; the native History menu, Command-Y, and General settings provide direct access to viewing or clearing it.
- Account settings show whether Astra owns both HTTP and HTTPS and can request complete macOS default-browser ownership.
- Links opened by other macOS apps enter Astra tabs. The interface follows the selected app language. Web language priority follows the ordered webpage languages in General settings after restart; the browser time zone is resolved at startup.
- Do Not Track is enabled by default, applies to Chromium and WebKit request paths and JavaScript surfaces, and can be changed from General settings.
- Explicit HTTP pages use Astra's existing in-app compatibility engine when the embedded Chromium network stack cannot reach a legacy server, while HTTPS browsing keeps its normal Chromium path.
- Integrated AI workspace for browsing and task assistance.
- A local prompt library saves selected webpage text and sent prompts, then supports task categories, search, reuse, editing, bulk deletion, and portable JSON import or export.
- ZenMux page vision and up to five removable image attachments with thumbnail previews.
- ZenMux can verify current claims with bounded Google and DuckDuckGo search plus public-page fetching, while treating retrieved content as untrusted data and blocking private-network targets.
- ZenMux requires a question, separate object list, explicit accounting basis, time rule, scope and exclusions, and purpose before research begins. It searches short entities before action and responsible-site queries, preserves source terminology and reporting dates, prevents overlapping accounts from being added, and returns an auditable object comparison table behind automated quality gates.
- The AI composer actively lays out wrapped text, keeps its viewport width stable while scrolling, expands for research briefs, and scrolls long drafts without overlapping or flickering lines.
- Paste images directly into ZenMux, or add a removable capture of the exact visible browser viewport from the composer, including the current standard video frame.
- ZenMux answers render GitHub-style Markdown tables and normalize common model-specific LaTeX wrappers before native math rendering.
- YouTube ad playback acceleration: detected ads play at 8× and the previous content speed is restored afterward.
- YouTube video pages expose a native sidebar digest action that uses available captions or audiovisual analysis to produce full-video chapters, evidence, timestamps, and explicit uncertainty through ZenMux.
- X and Twitter pages expose a native bookmark archive action beside the address bar and in the sidebar. Collection runs in the current signed-in tab without opening background tabs, supports pause, resume, and stop, and preserves full visible post details, image references, and link-only video records. The resulting Markdown can stay local or be sent to ZenMux for classification after explicit confirmation.
- Opening About Astra Browser checks the signed GitHub Releases channel for updates; downloads remain protected by Sparkle Ed25519 verification and Apple code signing.
- Website links for installed macOS applications, including Tencent Meeting SSO links, are intercepted before Chromium error handling and opened through Launch Services after explicit confirmation.
- Public web pages expose native bilingual immersive translation with progressive inline writeback, redraw recovery, selected-text translation, a target-language picker, and the configured ZenMux engine.
- Webpage display language preferences are configurable independently of the browser’s outward language priority.
- Repeated tab selections reconcile the visible content surface after rapid switches, loading transitions, or security-page focus handoffs.
- General language settings provide an ordered webpage display language list with add, remove, and priority controls.
- WebKit pages preserve source context for temporary Blob URLs and route Blob-backed card downloads into Astra's native download list.
- Selected text can be translated or looked up from the webpage context menu in one pointer-anchored card that updates in place, supports copying translated text, and saves dictionary results to a persistent Vocabulary Book with Markdown export.
- YouTube and other WebKit media pages support HTML element fullscreen.
- Mainland and H.264/AAC-first video sites use an in-app system media engine when the bundled Chromium codec set is insufficient, while YouTube keeps its Chromium VP9/AV1 path. X uses a persistent system WebKit session for reliable macOS media playback.
- Window close preserves tabs and live page state for the next Dock activation, while a fully closed final window now has a native fallback so Astra cannot remain running without a reopenable interface.
- WebRTC exposes no direct candidates, while camera and microphone access requires one-time approval.
- Ordinary pages use native browser interfaces. Strict fingerprint protection can be enabled per site for Canvas, WebGL, audio and device signals. Authentication compatibility remains site-dependent.
- Grok stays in its persistent Chromium session after sign-in, and X OAuth popups retain their originating page relationship.
- Chrome Web Store installs remain inside Astra and installed extension actions stay visible on Chromium-rendered pages.
- Newly opened YouTube and other Chromium-heavy tabs stay attached to Astra, and close promptly even if the underlying Chromium window has already disappeared.
- X and Twitter image viewers provide visible zoom-out, 100%–800% slider, zoom-in, percentage, and reset controls, alongside native trackpad pinch, wheel, double-click zoom, and drag-to-pan.
- Selected-text Google searches on X and other WebKit-rendered pages open in a new Astra tab instead of Safari, including selections inside text fields.
- Saved website credentials use an authenticated Keychain context so suggestion selection, Touch ID approval, and form filling complete as one coordinated flow.
- Browser automation traverses accessible same-origin frames, recognizes contenteditable and design-mode rich-text editors, translates nested-frame coordinates, and verifies that entered text persists before reporting success.
- X pages include a native local-first spam shield with whitelist precedence, reversible hiding, one-click Guard blocking with on-pill progress, a six-hour primary-source update check, GitHub mirror fallback, and manual database updates in General settings.
- Astra's icon and installation identity remain stable across restarts; the legacy Phi updater cannot replace the installed app.
- Google website sign-in remains available without associating the account with Astra at the browser level or enabling browser sync.
- Local-first controls for browser profiles, credentials, and AI configuration.

## Install

1. Download the notarized DMG from the link above.
2. Open the DMG and drag **Astra Browser** to **Applications**.
3. Launch Astra Browser from Applications.

Requirements: Apple Silicon Mac running macOS 14 or later.

## Build from source

The CEF distribution is intentionally not stored in Git. Prepare the compatible
CEF runtime from `https://github.com/Rajaniraiyn/CefSwift` at the commit recorded
in `patches/cefswift/UPSTREAM_REVISION` under `Vendor/CefSwift`, run
`scripts/apply_cef_swift_patches.sh Vendor/CefSwift`, open `Phi.xcodeproj`, and
build the `PhiBrowser-release` scheme with Xcode 26 or later.

Release helpers are available in `scripts/bundle_cef_runtime.sh` and
`scripts/notarize_dmg.sh`. Apple notarization requires your own Developer ID
certificate and notarytool keychain profile.

## Project origin and license

Astra is based on the open-source Phi Browser macOS client. Astra's builds are
independently maintained by this repository and are not official Phi Browser
releases.

Upstream source retains the [Apache License 2.0](LICENSES/previous-root-LICENSE.txt).
Third-party components retain their respective licenses.

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
