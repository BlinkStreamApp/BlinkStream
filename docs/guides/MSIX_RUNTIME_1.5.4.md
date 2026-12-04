# Store 1.5.4 runtime update — local evidence

Reviewed 2026-11-12. Scope: Microsoft Store.

## Final local build

- Recompiled from the public `v1.5.4` tag (`690ee65d61b666d8fea299e90309badc640c7a19`) with the Store build configuration, updated runtime and source notices.
- `src-tauri/target/msix/verified-1.5.4/BlinkStream_1.5.4.0_x64.msix`, 95,961,953 bytes, SHA-256 `f55ebd04975fc5713ea43e5606064cda8bb48328417ffeca73779176c2c89aac`.
- `BlinkStream-1.5.4-runtime-update-sources.zip` in the same directory, SHA-256 `360f6cff68d78552f32eb6f5c8f636bbe5152ad88ac98e27e84c5e0694b8cb6a`.
- MakeAppx pack and unpack passed. Verified Store identity, x64 manifest, executable, runtime files and visual assets. ESLint, 1,315 frontend tests and 35 release and Store checks passed.
- The package is unsigned. Installation and Store certification remain pending, as does verification of source correspondence for prebuilt Python dependencies. The source supplement remains local.

## Verified binary chain

Official release: https://github.com/streamlink/windows-builds/releases/tag/8.6.3-1
Tag resolves to `ee610eacb66fa6e45d6c7be82e649a1d8dfe6d63`.
Archive `streamlink-8.6.3-1-py315-x86_64.zip` SHA256:
`3b1f1470d4b135080a8107ca2917379ca3ff5acadbcdc215568b79eea1450497`.
Extraction: 213398975 bytes, original notices retained. Installed metadata confirms
Streamlink 8.6.3, Brotli 1.2.1, certifi 2026.10.23 and pycountry 26.2.16.

`Python/python315.dll` SHA256:
`6a4a3cbf529ec7af3386685dc6561657d52f3f68b7c43b91907d1857bd608428`.
PE FileVersion/ProductVersion both 3.15.2. Isolated `python.exe -I -c
"import sys; print(sys.version)"` reports
`3.15.2 (tags/v3.15.2:5e58eaad, Oct 26 2026, 19:48:09) [MSC v.1944 64 bit (AMD64)]`.
The official windows-builds config pins embed asset
https://github.com/streamlink/python-windows-embed/releases/download/20261026-1/python-v3.15.2-0-g5e58eaad-windows-x64-embed.zip
at SHA256 `c2465fc020a7e9ea590c61690c4aff766d73f879df79602a589fda96f19a3293`.
Downloaded asset matches that hash; its DLL matches the runtime DLL.
Embed workflow pins CPython `5e58eaad7c58df58dfa8ea549c87996e01dd1077`;
public peeled `v3.15.2` agrees and source `Include/patchlevel.h` says 3.15.2.
This establishes observed version and upstream chain, not a reproducible binary build.

FFmpeg executable SHA256:
`78ead654133d8f35978fe22d982998f568f29efef07505045914ff51b8fd6eb0`.
BUILDINFO SHA256:
`75d370e83ddec61ee862ee6880e986bf18a91ff98ec3491961775e7bdfb0a5a0`.
Both match entries streamed from the previous 8.6.2-1 archive exactly.
Build commit `7def83d2a56f837b9dbb4b46e0d8b4617fa44cca`, build
`ffmpeg-n9.0.1-6-g9d4ca21220-win64-gpl-9.0`; existing GPL configuration unchanged.

## Source preparation and recovery

Run `scripts/prepare-msix-sources.ps1`, then `scripts/bundle-msix-sources.ps1`.
Default output is the separate `BlinkStream-1.5.4-runtime-update-sources.zip`.
`-Historical` explicitly selects the original 1.5.0 preparation/bundle instead.
26 pinned inputs in `src-tauri/msix/runtime-update-sources.json` cover CPython,
embed build scripts, portable build scripts, Streamlink, and all 22 other installed
Python distributions, including their source notices. Each URL, SHA256 and size is
recorded. PyPI sdists were checked against official version JSON SHA256 values.
Archives were downloaded only; upstream build scripts were not executed.
This new supplement must accompany the historical FFmpeg source/cache companion
and pycountry editable iso-codes/generator supplement. Historical certifi sources
alone do not cover certifi 2026.10.23; the update contains its new sdist.
See MSIX_RUNTIME_SOURCES.md and MSIX_PYTHON_SOURCES.md for historical sources.
Do not replace published historical archives or claim the update has a public URL.

Recovery: preserve the old runtime cache, candidate and source companions. A missing
update archive is downloaded again from its pinned HTTPS URL; mismatched bytes stop
preparation before bundling. Runtime extraction uses a fresh bounded staging directory,
checks the full archive hash before extraction and checks DLL/FFmpeg/BUILDINFO hashes.
The packer compares every runtime file after unpacking, including metadata/licenses.
The update bundle excludes binaries; downloaded private assets remain ignored.

## Precise remaining provenance gaps

Python embed workflow runs `PCbuild/get_externals.bat` for pre-built external
libraries; the source build branches in that workflow are commented out. CPython
source plus the embed workflow do not establish full source/patch/compiler-input
correspondence for those external binaries. No invented immutable external pin or
bit-for-bit rebuild is claimed. Official package sdists and wheel metadata identify
versions but do not prove exact wheel/native-extension build environments or all
vendored native input correspondence. Complete that review before distribution.
Historical FFmpeg cache availability has not been revalidated in this task; its
recorded correspondence applies to unchanged bytes, not to the new Python runtime.
No credential-backed GitHub artifact recovery was attempted.

## Release stages, references and gates

Local chain: source/hash verification -> fresh runtime staging -> Store-only Tauri
build -> MakePRI -> MakeAppx -> unpack and hash verification. Store profile removes
updater permissions and artifact generation. WebView2 remains an external dependency.
SDK requirement: Windows 10 SDK 10.0.26100.0, x64 MakePRI/MakeAppx; installed Node,
project dependencies, Rust toolchain and cached Cargo crates are reused.

GitHub release workflow is separate: quality -> build -> manifest verification ->
tag-gated publication. Signing references `secrets.TAURI_PRIVATE_KEY` and
`secrets.TAURI_KEY_PASSWORD`; upstream deploy references `secrets.GITHUB_TOKEN`.
Only reference names were inspected. No value was read, no upstream job triggered.
Local MSIX preparation needs none of those secrets and performs no signing.

Distribution gates: independent review, complete source correspondence/publication,
Store runtime smoke in an authorized test environment, CI and Store certification
remain open. Never recover by shipping the vulnerable runtime as a new release.
If verification fails, retain artifacts for diagnosis and stop promotion.

## Actual local validation

- `node --test scripts/build-updater-manifest.test.mjs scripts/check-release-docs.test.mjs scripts/check-msix.mjs`: 35/35 pass. Initial added test used wrong package-name casing; corrected to actual `brotli` metadata, then all passed.
- PowerShell AST parsing: all `scripts/*msix*.ps1` pass.
- Both preparation and bundle scripts executed successfully; all 26 pinned source archives verified.
- `runtime-binary-inventory.json`: SHA256/size for 100 executable/DLL/PYD/ZIP files, 93 changed or newly named against 8.6.2-1. Retained in source companion. Full package inventory is ignored beside the local candidate.
- Local packaging-only candidate: `src-tauri/target/msix/repack-1.5.4/BlinkStream_1.5.4.0_x64_runtime-8.6.3-1_unsigned.msix`, 95386823 bytes, SHA256 `d85f155f14e35886adcbbf596f401e4938e7f6f0f250f9b49e465a32289ed64e`.
- Base local MSIX SHA256 `f89a4fb31c87fdf15134d6c4df93d031ef48e69255a681000a7071343dede364`; reused Store executable SHA256 `98d4bbd1bb6592ab24cd211efa46a775cd03bf736f4c10ded45148d33d51724a`. Manifest version 1.5.4.0/x64; same Assets and resources.pri. This is a runtime-only repack, NOT a fresh compilation of current product source.
- Staged only original Assets, manifest, executable and PRI from the unpacked base, current THIRD_PARTY.txt and freshly verified 8.6.3-1 runtime. Original block map was not reused. MakeAppx pack/unpack exit 0; all 2019 staged payload files match unpacked hashes. MakePRI dump exit 0 and expected taskbar resource path present. Logs, candidate receipt and package inventory reside in the ignored repack directory.
- No MSIX installation, GUI/playback smoke, new application compilation, signing, credential access, CI execution or Store submission. Prior package and private assets preserved.
- Negative checks: a corrupt archive in an isolated source-preparation fixture is rejected with Source mismatch; runtime staging outside target/msix is rejected before extraction. Both pass.
