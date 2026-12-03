# Motion Dock releases

Production remains the existing GitHub main branch and Vercel jgm-website project.

- Download page: /plugins
- Signed release feed: /updates/motion-dock/latest.json
- Public installer: /downloads/motion-dock/Motion-Dock-VERSION.zxp
- Legacy update archive: /downloads/motion-dock/Motion-Dock-VERSION.zip

The extension source is in the Motion Dock Codex workspace, separately from this repo.

## Publishing

1. Finish and test the extension. Bump manifest, host hello version, UI and readme.
2. Run work/sign-motiondock.cjs in its workspace. Signing and publishing both first
   validate the manifest with Adobe’s official CEP 7 XML schema. It uses Adobe ZXPSignCmd 4.1.3,
   signs with the private Joseph G Media certificate and a DigiCert timestamp,
   and verifies the ZXP signature. Signing requires network access for timestamping.
3. Run work/publish-motiondock.cjs with the website checkout path. It verifies
   the ZXP, prepares the legacy ZIP, and signs a feed containing hashes and sizes
   for both files. It does not deploy.
4. Review/build the website, commit the new archives/feed, then push main.

Never change bytes at an already published versioned URL. Use a new version.

## Signing credentials

Private credentials live outside Git under Documents/Codex/Release Keys/Motion Dock:
- signing-private.pem signs the update feed. Its public key is pinned in installed panels.
- zxp-signing.p12 and zxp-password.txt sign Adobe ZXP packages.

Keep private backups. Do not commit/upload credentials, regenerate them casually,
or put their values into logs. The ZXP uses a self-signed certificate; this is not
Adobe Marketplace approval or an independently verified publisher identity.

## Updating

From 2.8, Updates > Install downloads the complete signed ZXP and verifies its
hash/size against the RSA-signed feed. An external worker installs the full package,
including META-INF signature metadata. Every installed file and the complete file
list must match the signed package. The publisher verifies Adobe's signature before
the feed is signed. No unsigned modifications to a signed release are introduced.

The worker validates paths, duplicate filenames, symlinks, size limits, bundle ID,
version and the pinned release key. A per-install mutex prevents concurrent updates.
It backs up the full managed installation and rolls back on write/verification errors.
Backup location: %APPDATA%/Motion Dock/updates/backups. Reload panel completes the update.
Real Windows file-lock failure, rollback and resulting Adobe signature are tested.

The existing local computer was upgraded directly to 2.8 using the tested worker.
Other computers on 2.7 need one final ZXP install to acquire the direct updater.
Older unsigned installs can still use the ZIP feed path; future 2.8 updates prefer ZXP.
The legacy ZIP remains in the feed for older clients. It must never be copied over
a signed install using the old client/host/CSXS-only worker.

For local development updates to an existing signed panel, sign a new version and
use the complete signed-package worker. The old development file copier is guarded.

Preferences, saved expressions and ROI Patch Manager records live outside the package.
The public ZXP contains client, host, CSXS, user instructions, licences and its signature.
It contains no CMD installer, vendor JSXBIN/AEX, private credentials or review reports.

## Source review

A technical crop/easing provenance review is in the Motion Dock workspace outputs.
It found no substantial verbatim matches or bundled vendor binaries. Earlier recovered
reference scripts were examined, so this is not a clean-room claim or legal clearance.

## Mobile fonts

Root Vite base and locally hosted fonts repair the old /assets/fonts 404s.
The homepage retains its existing Monument styling. Plugins uses Anybody and Barlow.

## Installer compatibility correction (2.8.1)

The old manifest used Width before Height and MinSize before MaxSize. Adobe's
official schema requires Height before Width, and Size then MaxSize then MinSize.
2.8.1 corrects the order without changing panel dimensions or supported AE versions.
The AE 26.x range [26.0,27.0) is valid and remains unchanged.

Both signing and publishing now run work/validate-motiondock-manifest.ps1 against
the official ExtensionManifest_v_7_0.xsd before emitting any release. A deliberate
invalid-manifest regression check verifies that old ordering is rejected.

The website now links to the current aescripts ZXP/UXP Installer instead of the
ExManCmd-based installer at zxpinstaller.com. The exact warning on the user's home
machine remains subject to retesting there; schema validation alone does not prove
that a particular Adobe app-registration/installer detection issue is resolved.

## Project folders (2.9.0)

The Project tab creates only checked AE Project-panel folders. Every folder is
optional; choosing a child includes the required ancestors. Select all and Clear
selection are supported. Choices persist in the existing local preferences.
The host validates choices, resolves existing folders before making changes,
recognises older numbered folder names within the correct parent, and rolls back
new folders if construction fails. No active comp is required. Nothing runs at startup.

Comps has Scenes, Characters and Precomps; main comps stay directly under Comps.
Assets includes AEP/AI/PSD Imports, Audio categories, Footage, Images/Logos and
Textures. Pre-renders, Reference and Archive are individually selectable roots.
No disk folders are created, and existing items are not moved or renamed.

AE's separate New Project loads template preference must be disabled by the user
if they want the old startup template to stop loading. Motion Dock does not change
application preferences. ROI workflow changes remain paused.

Updates also recognise the installer-created Motion Dock folder name while retaining
bundle identity, pinned-key, path and signature-package checks.

## Label sync (2.10.0)

Project > Label colours adds Auto-sync, Sync now and Follow folder. Auto-sync is
opt-in and remembered locally. It polls while the panel is open; it waits during
renders and other panel actions. Quiet ticks do not add Undo steps or status spam.

The first scan preserves existing source and timeline colours. New sources inherit
their immediate folder label. Existing source items keep their own labels unless
the user selects them in the Project panel and chooses Follow folder. A manual
source-label change disables inheritance for that source. Folder labels are never
inherited recursively. Timeline layers follow their source unless they have custom
labels. Locked layers are skipped until unlocked and scanned again. Source changes
use AVItem.usedIn to scan affected compositions, and the active comp is monitored
for new layers and manual overrides. No job-specific colour names are hard-coded.

Watch state stays in the current AE project/session and survives panel host reloads.
Switching projects establishes a fresh baseline. No sidecars, project comments,
markers, XMP or label-preference changes are used. Only label attributes change;
failed writes restore previous values. Background failures stop the watcher.

Logic tests cover the Tai Kwun source/character exceptions, imports/moves, every
source instance, manual labels, render/lock handling, project boundaries, Undo and
write rollback. Browser tests cover opt-in/persistence/error pause/compact layout.
The live read-only AE check did not return a result and is not counted as passed.
Auto-sync remains off by default; enabling it on a live project is a user action.
