# Project Article Sync Workflow

Use this workflow whenever project articles on the personal website are added, refreshed, or reviewed. `AGENTS.md` routes future project-article tasks here. The registry below is canonical; do not scan drives or every Codex workspace to rediscover projects.

The default scope is the requested project plus a review of the existing registered collection for meaningful additions, corrections, and retired features. Follow an explicit user limit such as "only update this article". Run on invocation; this workflow does not create a schedule, a background agent, or a new chat.

For a Projects-only visual/layout request, run the inventory but keep source synchronization out of scope unless requested. Follow the visual standard from the template, preserve article content and source review dates, and verify that other website routes retain their existing appearance. A layout check does not establish source freshness or a new review baseline.

## Quick start

1. Read this workflow and [the article standard](project-article-template.md).
2. Run `git status --short` and `npm run projects:audit`.
3. Compare local changes, upstream revisions and relevant releases. For a full sync, correct the affected local READMEs before editing website articles.
4. Validate affected documents and articles, then record only the source snapshots actually reviewed.

Useful prompts:

> 跑一下 Projects workflow。核对本地和 GitHub 变更，先更新相关 README，再同步网站文章和截图。

> 按 Projects workflow 添加这个项目：<local path or repository URL>，并检查已有项目有没有值得补充的更新。

> 按 Projects workflow 检查并更新已有文章，保留原来的项目日期和技术深度。

> 按 Projects workflow 只检查更新，先给我差异清单，不修改文章。

## Source of truth

The source project's current README and explicitly linked component READMEs are authoritative for features, setup, architecture, links, privacy behavior, and project status. Use linked design documents and focused source files to substantiate technical details. The article is a public-facing derivative with the technical depth of a useful README and the flow of a project write-up; do not copy the source README line by line.

Treat “跑一下 Projects workflow” or an explicit request to sync both sets of documents as a full sync. For article-only work keep source repositories read-only. A check-only request leaves all files and review records untouched. The audit command itself always inspects locally unless invoked with the separate review-recording option.

### README review during a full sync

After the source comparison in step 2, check the root and affected component READMEs against the implementation and relevant tests. Correct only substantiated gaps in usage, behavior, setup, architecture, storage or deployment. Preserve each project's language, organization and existing edits. Read its own instructions first. If a local change overlaps, inspect the diff and leave any ambiguous passage untouched. Keep code, configuration, private data and unrelated files out of scope.

Review each README diff and its links before using it for the essay. Keep local-only work separate from released behavior. For missing checkouts, review the authorized remote revision, report any needed upstream documentation fixes, and leave local status unverified. Never use a temporary inspection copy as a new checkout baseline. Report README and article outcomes separately. A full sync grants no permission to commit, push or deploy.

## Project registry

| Article slug | Website article | Source workspace | Read first | Website assets |
| --- | --- | --- | --- | --- |
| `auto-pptx` | `src/content/projects/auto-pptx.md` | Local source path is currently missing; former path: `C:\Users\ducenhan\Desktop\ppt转pptx` | Article plus [GitHub repository](https://github.com/handeesome/ccg-bremen-auto-pptx) | `public/images/projects/auto-pptx/` and `public/demos/auto-pptx/` |
| `google-scholar` | `src/content/projects/google-scholar.md` | `C:\Users\ducenhan\Desktop\google-scholar-extension` | `README.md` and [GitHub repository](https://github.com/handeesome/google-scholar-extension) | `public/images/projects/google-scholar/` and `public/demos/google-scholar/` |
| `hugo-book` | `src/content/projects/hugo-book.md` | `D:\my-projects\香草山\xiangcaoshan` | `README.md` | Add future images under `public/images/projects/hugo-book/` |
| `second-brain` | `src/content/projects/second-brain.md` | `D:\my-projects\obsidian\secondBrain\第二大脑` | `README.md` | Add future images under `public/images/projects/second-brain/` |
| `tcg-card-manager` | `src/content/projects/tcg-card-manager.md` | `D:\my-projects\卡牌交易助手` | `README.md` | `public/demos/tcg-card-manager/`; add images under `public/images/projects/tcg-card-manager/` |
| `notion-widgets` | `src/content/projects/notion-widgets.md` | `C:\Users\ducenhan\Desktop\Notion_Widgets` | `AGENTS.md`, root `README.md`, then the README of each changed widget | `public/images/projects/notion-widgets/` |
| `pnyl` | `src/content/projects/pnyl.md` | `C:\Users\ducenhan\Desktop\信仰大富翁` | Root `README.md` and [GitHub repository](https://github.com/handeesome/pnyl). Read a subproject README only when that subproject changed | Add future images under `public/images/projects/pnyl/` |
| `score-karaoke-studio` | `src/content/projects/score-karaoke-studio.md` | `C:\Users\ducenhan\Desktop\歌谱文字滚动` | Root `README.md` and [GitHub repository](https://github.com/handeesome/score-karaoke-studio) | Add future images under `public/images/projects/score-karaoke-studio/` |
| `learning-guide-live` | `src/content/projects/learning-guide-live.md` | Local source path not yet registered; covers Learning Guide Live and its Private Meeting Room derivative | [Learning Guide Live README](https://github.com/handeesome/learning-guide-live) and the authorized [Private Meeting Room repository](https://github.com/handeesome/private-meeting-room) | `public/images/projects/learning-guide-live/` |
| `personal-website` | `src/content/projects/personal-website.md` | This repository: `D:\my-projects\personal website\my-website\vite-app` | Root `README.md` and relevant files named in the requested update | Add future images under `public/images/projects/personal-website/` |

## Update procedure

### 1. Inventory and source access

Run the audit before editing. It reads the registry and local source metadata, compares recorded source/article fingerprints, and reports one status per article. It makes no network requests, reads no credentials, and does not change source repositories.

| Audit status | Required next step |
| --- | --- |
| `no-baseline` | Compare the current README and article before establishing a baseline. This means unverified, not newly changed. |
| `changed` | Compare the source commits, selected source-file hashes, and article with the last reviewed snapshot. |
| `working-tree-review` | Inspect relevant uncommitted source changes as well as the README; preserve all source work. |
| `unchanged` | Local HEAD, selected files, and article match the recorded baseline. Skip repetitive local rereads, then check the upstream revision or relevant releases through authorized read-only access. |
| `remote-check-required` | Read the current remote README and relevant commits/releases through authorized access. |
| `source-unavailable`, `readme-unavailable`, `git-status-unavailable`, `article-missing` | Resolve with the known source/URL or report the exact gap. Continue unaffected work. |

The audit fingerprints root `README.md`, `AGENTS.md`, `docs/DESIGN.md`, `docs/ARCHITECTURE_DECISIONS.md`, local HEAD, and the website article. Git working-tree checks also flag non-ignored untracked work. It does not prove feature parity, inspect all component READMEs, or verify remote deployment state. Agent review supplies those checks. For this website's own article, distinguish changes to the product from article-maintenance changes to avoid a self-update loop.

Check only mapped local paths. If a source root contains `AGENTS.md`, read it before using that source. Then follow **Read first** and relevant linked documents. For a missing local path, use its known repository URL; do not search unrelated drives. Prefer an existing authorized connector or CLI for private sources. A 404 or lack of access means unverified, not deleted or unchanged. Never extract credentials merely to satisfy this workflow; use existing authorization and the environment's approval rules. Do not request secrets in chat or record them in review files.

The registry is the scope boundary. Add a row for a newly supplied project. Related projects may share one article when requested, with every source listed in **Read first**. Remote combined articles require every listed repository to be checked separately.

For a registered Git source with an origin, check its current upstream revision and relevant release/README changes through authorized read-only tools, even if the local fingerprint is unchanged. Do not fetch, reset, or update the source checkout to do this. If upstream differs, inspect that difference alongside the current local work before deciding which claims are current. If network access is unavailable, report "local source checked; upstream unverified" instead of claiming the project is fully current. Projects with no upstream can be reviewed from their mapped local source alone.

### 2. Compare the existing collection

For each entry needing inspection, compare its current article with source evidence. Use the previous ledger date, known commit, and relevant `git log`/`git diff` history to narrow the read; an arbitrary recent commit count is not proof that all changes since review were covered. On the first run, old ledger dates are context, not exact fingerprints.

Look for:

- capabilities added, removed, renamed, or moved out of scope;
- architecture, data model, persistence, external-service, privacy, or deployment changes;
- implementation challenges now solved and worth explaining;
- changed setup, packaging, supported platforms, live links, downloads, and demo limitations;
- old claims contradicted by the current implementation;
- source-documented verification evidence and its limits.

Create a compact internal disposition for each inspected article: update needed, reviewed/no article change, or blocked/unverified. A commit or version bump alone does not require a paragraph. For normal add/update requests, integrate supported, relevant changes in available existing articles as part of the task. For an explicit audit-only request, return the difference list without editing articles or recording them as synchronized.

Do not run applications, source test suites, paid media/LLM calls, or production workflows merely to find article updates. Read documented evidence and distinguish it from checks performed in this task. If a README and implementation disagree, resolve the affected claim with focused evidence or state the uncertainty.

### 3. Write to one standard

Use [project-article-template.md](project-article-template.md) for the required substance and outline. The expanded `score-karaoke-studio.md` and `learning-guide-live.md` articles are current examples of technical depth, not text to duplicate.

Explain the purpose, main workflow, component responsibilities, data flows, concrete implementation challenges, design tradeoffs, and relevant verification/deployment scope. Attribute libraries and services accurately. Keep the first-person voice, preserve existing project dates, and integrate updates into the article instead of appending a changelog. Omit irrelevant outline sections. Do not pad a small project to match a larger system.

New Markdown files under `src/content/projects/<slug>.md` are discovered automatically by `Projects.jsx` and `ProjectPage.jsx`; ordinary additions do not need route or component changes. Check the front matter's title, date, description, and tags. Keep source and demo links accurate, label private repositories as requiring access, and do not publish private operational details.

### 4. Include representative screenshots

Screenshots are a default part of the article, not an optional finishing touch. For projects with a visible interface, include at least one representative real screenshot that helps a reader understand the product. When adding or updating an article, check whether its screenshots cover the current main workflow and any newly described component. Add one or two focused views or interaction states when a single overview cannot explain the change. Keep existing screenshots when they remain accurate; do not recapture them merely because another review ran.

Prefer a maintained current source screenshot. Otherwise render the real UI using the applicable browser or desktop skill. Use isolated example data and an isolated profile/data directory for capture whenever the app normally opens personal content. Clearly identify sample scores, synthetic audio, sample questions, or other demonstration data in the caption. Capturing the UI does not establish that an external integration, media model, or production workflow was tested.

Use the strongest overview as the first Markdown image so it becomes the list preview and article hero. Check presentation metadata so an older illustration does not override the new screenshot. Put additional screenshots next to the behavior they explain, with descriptive English alt text/captions. Illustrations can supplement a screenshot, but must be labeled and must not stand in for a real interface capture. For projects without a visual interface, use an actual result or relevant output when it helps; do not invent a screen just to meet a screenshot count.

Save final assets under `public/images/projects/<slug>/` with descriptive lowercase filenames, open each new image at original detail, and inspect it before linking. Check readable text, useful framing, complete interaction states, and image loading/enlargement in desktop and narrow light/dark article views. Never include credentials, private notes, actual invitation codes, gallery editing IDs, personal records, or production data.

If the source or runtime is unavailable and a trustworthy screenshot cannot be obtained, complete the available work and explicitly report the missing image and reason. Do not present a mockup as a screenshot or record screenshot capture as a fresh source synchronization review.

### 5. Validate and record

When articles/assets changed, run `npm run build` once for the completed batch and preview affected list/detail routes. Verify headings, inline code, images, external links, light/dark themes, and narrow layouts. Use the browser skill for browser verification. Reuse passing checks when nothing relevant changed; documentation or audit-tool-only work needs focused syntax/CLI/diff checks rather than another application build.

Finish with `git diff --check` and `git status --short` in the website and for each edited source README. Recheck source HEAD and relevant working files before recording. Do not deploy or push without authorization.

After actually comparing a local source and its final article, record its fingerprint:

```powershell
npm run projects:audit -- --record-reviewed score-karaoke-studio --note "Compared README and timing/rendering implementation with the final article."
```

Do not run the record command for every detected entry or just to make the audit green. Recheck if the source changed during review. Recording is appropriate for a completed review with no article change as well as for an updated article. Store only metadata and short evidence notes in `docs/project-source-reviews.json`, not source contents or credentials. Remote-only sources stay manual checks in this local tool; record the exact repository/commit or README evidence in the human ledger below and never mark them locally unchanged.

Update the human ledger for every completed source/article comparison; preserve the previous date for blocked entries. In the final response report: articles added/updated and the substantive additions, entries reviewed with no change, unavailable/unverified sources, and validation performed. Keep it concise and separate source-documented tests from tests run here.

## Current review ledger

The 2026-12-20 review covers ten articles and eleven upstream repositories. A remote review date below applies only to the listed revision. Keep the previous local fingerprint when a mapped checkout is missing. Local README edits and website updates remain unpublished.

| Article | Last reviewed | Source snapshot used |
| --- | --- | --- |
| `auto-pptx` | 2026-12-20 | Remote `39af549203088c81b656d3887e4a46733b8d0020`, README.MD blob `0c103abd5da6640edad2e87078683036458282c7`. Conversion workflows unchanged. Local checkout unavailable. |
| `google-scholar` | 2026-12-20 | Remote `98a19d97d42304fb285a63636c663d63e29a4185`, README blob `7ab88683c692cf75e9466b0069c8e80b2752db63`. No change to visit tracking or Notion sync. Mapped checkout unavailable. |
| `hugo-book` | 2026-12-20 | Local and remote `922fc44004a88cce7977db8054836721de222f4c`. Checked React shelf, reading progress and regressions, chapter player, passage selection, automatic following and music index. Updated local README and article, captured shelf and player. Excluded untracked preview data. |
| `second-brain` | 2026-12-20 | Local `b852b25f`, upstream `ddfeb757d2a2916ba0df54dba4d2df8d6fd43c69`. README, project guidance, vision, workflows and system scripts agree. Existing article retained. Private notes excluded. |
| `tcg-card-manager` | 2026-12-20 | Local and upstream `b1dc5e2fe60cd821d71c5c9a63c947ebd3183b9e`. Previously reviewed working README and article still agree on collection, scheduler and incomplete API work. Kept local research intact. No portfolio or collector access. |
| `notion-widgets` | 2026-12-20 | Local and remote `23a284faf02f9adadb24c00e3d6285fe105a707c`. All four public routes returned this Worker revision. Reviewed component docs, deck transitions, locking, weather cache and retries, gallery parameters and devotional embed. Updated root README, article and three screenshots. |
| `pnyl` | 2026-12-20 | Remote `88931d754fb85666f70af7d0e64fd2a6fcb4949b` and README blob `0e2a7330a6555e808a188b3949df6b0dcc698b95`. Remote activities unchanged. Mapped checkout unavailable, so prior local debate work remains unverified this round. |
| `personal-website` | 2026-12-20 | Local `2bf92e8e3c4a6ec33ae674023eefe388fd4f01b8` and upstream dev `089fc9078b84c34a8be09b69ba79bea03f454c8c` differ only in generated Toggl data. Reviewed loader, article UI and maintenance flow. Updated workflow, README and essay. Reused public README timeline screenshot. |
| `score-karaoke-studio` | 2026-12-20 | Remote HEAD and published v0.1.17 tag `87da1544d26ee01d5133e45fe48600a4c18c9910`. Compared the README, five releases since v0.1.12, partitions, export job and regression cases. Updated repeated regions, cross-page numbering and safe regeneration. Mapped checkout unavailable. Kept the sample editor image. |
| `learning-guide-live` | 2026-12-20 | Public `c040d9d2f1f6ff3f46db3de8396fcdb99ecfac50` and authorized private derivative `df78a40d1570099eb3065a84e088f6b1888697ac` both retain the previously reviewed README blobs. No article change. No local mapping. |

Website build passed. Verified the list and four changed articles at 320, 390 and 1366 px in both themes, including image dialogs, keyboard dismissal and contents links. Checked the twelve distinct public links. Source application suites, media processing and production database operations were outside this review.

## Previous review (2026-10-29)

| Article | Last reviewed | Source snapshot used |
| --- | --- | --- |
| `auto-pptx` | 2026-10-29 | Remote HEAD `39af549203088c81b656d3887e4a46733b8d0020`, actual `README.MD` (blob `0c103abd5da6640edad2e87078683036458282c7`) and focused application.py routes. Added batch template conversion, first-slide audio reuse and runtime scope; removed disabled Google Drive claim/image. Local source remains unavailable. Follow-up: remote HEAD `39af549203088c81b656d3887e4a46733b8d0020` and README.MD blob `0c103abd5da6640edad2e87078683036458282c7` still match the completed review above. No article change; mapped local checkout remains unavailable. |
| `google-scholar` | 2026-10-29 | Local README and focused background.js sync/storage checks; remote HEAD matches local `98a19d97d42304fb285a63636c663d63e29a4185`. No article change needed. Follow-up: reviewed local source/article fingerprint unchanged; upstream HEAD still `98a19d97d42304fb285a63636c663d63e29a4185`. No article change. |
| `hugo-book` | 2026-10-29 | AGENTS, root README, complete scripts/README-audio-sync.md, reading progress/preferences and audio-text-sync source checks. Remote HEAD matches local `8c72d869083982003b99e7eee10e2260fc506e66`. Added reading state, typography, paragraph synchronization, offline scope and documented test layers. Follow-up: source documentation hashes and upstream HEAD `8c72d869083982003b99e7eee10e2260fc506e66` unchanged. Current article, including the text/audio preparation explanation added after the recorded article fingerprint, agrees with maintained documentation. No article edit in this run. |
| `second-brain` | 2026-10-29 | Local AGENTS, README, Vision v2, user guide and focused validator source. Upstream `ddfeb757d2a2916ba0df54dba4d2df8d6fd43c69` checked via normal Git access and existing remote objects; no differences from local HEAD in reviewed system docs/workflows/scripts. Replaced obsolete confirmation queues with automatic evidence-aware maintenance. Private note contents were not used. Follow-up: reviewed documentation unchanged; upstream remains `ddfeb757d2a2916ba0df54dba4d2df8d6fd43c69` and reviewed system docs/workflows/scripts still match. Private note and generated-index changes excluded. No article change. |
| `tcg-card-manager` | 2026-10-29 | Local README, COLLECTOR_README.md, JIHUANSHE_API.md, server.py and scripts/price_alerts.py; includes uncommitted local documentation/research. Remote HEAD matches committed local `b1dc5e2fe60cd821d71c5c9a63c947ebd3183b9e`. Corrected source list, distinguished ADB collection from incomplete direct API, and added targets, scheduler receipts and recoverable mutations. No holdings, credentials or live collectors read/run. Follow-up: reviewed README fingerprint and upstream `b1dc5e2fe60cd821d71c5c9a63c947ebd3183b9e` unchanged. Dirty API research remains covered by the existing article and its incomplete-query limitations. No article change; no collectors, holdings or credentials read/run. |
| `notion-widgets` | 2026-10-29 | AGENTS, root/questions/gallery READMEs, question app/cloud/dashboard logic, SQL deck locking/revisions/access boundaries and gallery image preparation compared with final article. Remote HEAD matches local `df90654dc1188ed169727573ba433b334ecf7491`. Added question-box workflow, isolated editable preview, Realtime/RPC synchronization, conflict recovery, local/cloud storage, and actual WebP/PNG output handling with migration/HEIC limits. Source tests and production database not run; existing screenshots retained. |
| `pnyl` | 2026-10-29 | Local root and debate READMEs; remote root/debate READMEs, recent task clarification patch, and existing Git-object differences against upstream `88931d754fb85666f70af7d0e64fd2a6fcb4949b`. Local branch has additional debate-flow work; reviewed docs agree across both versions. Added shared stage/data/privacy architecture and rehearsal behavior without presenting local-only additions as deployed. Follow-up: reviewed documentation and local HEAD unchanged; upstream remains `88931d754fb85666f70af7d0e64fd2a6fcb4949b`. Previously reviewed local debate differences remain explicitly local; untracked outputs excluded. No article change. |
| `personal-website` | 2026-10-29 | Current README, Projects loader/header/article implementation and maintenance workflow. Upstream dev `02a8be06db13e41d227e0a7c33ef60f052ab7cd7` differs from local committed HEAD only in generated Toggl data. Added the current uncommitted Projects presentation and source-review workflow; no deployment claimed. Follow-up: current README, Projects loader/article implementation and updated workflow compared with article. Upstream matches local `5c34acbe674fd1d2e393e7ed011a015b0a1afafa`; product improvements already covered, remaining changes are article maintenance/generated data. No article change. |
| `score-karaoke-studio` | 2026-10-29 | Local v0.1.12 README/release notes, App import flow, projectActions, waveform worker/cache/watcher, updater/cache implementation and regression sources compared with final article. Added project transitions/append/delete behavior, background HTDemucs refinement, stale-audio isolation, manual update/proxy retry and frontend cache preservation. Final recheck caught the completed v0.1.12 commit during review: clean local/upstream HEAD `1a5f92072eaddc2040fee90be5d06cee86bacca2` and published v0.1.12 Release confirmed through GitHub API; article and snapshot updated to that final state. Source tests/media processing not run. |
| `learning-guide-live` | 2026-10-29 | Follow-up: public HEAD still `c040d9d2f1f6ff3f46db3de8396fcdb99ecfac50`, README blob `cc08a5a09b70f0fa45851097a79b8e7148a413f0`. Private Meeting Room checked through existing Git SSH authorization using a temporary bare snapshot: HEAD `df78a40d1570099eb3065a84e088f6b1888697ac`, README blob `6183ce6ac772e7c6011d92d5c08d8834cf217e8d` unchanged from prior review. Combined article retained; private repository still requires access. |

2026-10-29 collection run: updated seven existing articles and retained three after source comparison. All ten front-matter records and local article asset/demo links passed validation; original dates were preserved. The production build passed with the existing large-chunk warning. The seven affected detail routes passed desktop and 390px light/dark rendering, contents-target checks, image loading and overflow checks; the Second Brain example renders five dialogue messages. The initial offscreen-frame image check was inconclusive because of lazy loading; explicit loading confirmed every referenced image. Source application tests, media services and price collectors were not run. Auto PPTX's missing local checkout was resolved with its public source; the two remote-only entries intentionally remain `remote-check-required` in the local CLI. Dirty source worktrees intentionally remain `working-tree-review` after recording, rather than being marked clean.

2026-10-29 follow-up collection run: updated only Notion Widgets and Pujian; the other eight articles were retained after the source/upstream checks above. Local review fingerprints were recorded only after comparison. The completed article batch passed the production build (existing large-chunk warning), plus 18 browser checks across the two detail routes and Projects index at 320px, 390px and 1280px in light/dark themes. Updated text, contents targets, explicit image loading and horizontal overflow passed; four narrow article views and the desktop article were visually inspected. Pujian was rechecked and rebuilt after its v0.1.12 commit/Release appeared during review. Source application tests, model processing and production database operations were not run.

2026-10-29 screenshot follow-up (visual scope): added real question-box cover/revealed captures in local mode and a Pujian editor capture using an original sample score and synthesized audio in an isolated data directory. The source UI was served unchanged; the sample waveform was computed from the synthesized audio without running a separation model. Updated Pujian presentation metadata so the screenshot appears in the featured preview and hero. Added the default screenshot requirement to this workflow and the editorial template. All three final images were inspected at original detail. Production build, 18 route/width/theme rendering checks, all new-image enlargement checks and Escape dismissal passed. Initial short-delay enlargement results for offscreen question images were inconclusive; scrolling into view and waiting for the rendered dialog confirmed them. No source synchronization baseline or review date was advanced by this visual work.

When a future sync changes an article, update its ledger row in the same edit. Add a row when another registered article is reviewed.

## Prompt for future use

> Follow `docs/project-article-sync-workflow.md` to add/update `<project names>`. Run the source audit, review the registered collection for meaningful changes, apply `docs/project-article-template.md`, update supported article content, validate the affected pages, and record only reviews actually completed. Keep source projects read-only and report unavailable sources without treating them as unchanged.
