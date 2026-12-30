# Staff Engineering Review — `zealot-en-locale`

**Date:** 2026-12-29 (review executed 2026-12-30)
**Reviewer:** goose (staff-engineer static review, read-only; no services restarted, no sudo used)
**Scope:** first-party delta only. This directory is a **worktree of the vendored upstream clone**
`../zealot` (`git dir: ../zealot/.git/worktrees/zealot-en-locale`), branch `en-locale-default`,
carrying **3 local commits** on top of upstream `b6597f3b`. The single changed path is
`config/locales/zealot/en.yml`. That file is **live production config**: it is bind-mounted
read-only into the running Zealot container at
`../zealot-en-locale/config/locales/zealot/en.yml:/app/config/locales/zealot/en.yml:ro`
(`../zealot-deploy/docker-compose.yml:44`).

**Verdict: B — the localization work itself is careful and correct; the mechanism that deploys it
is not, and it has already silently broken 21 UI strings in production.**

| Area | Grade | Note |
|---|---|---|
| Translation quality / edit discipline | **A−** | 169 strings restyled, **0** interpolation mismatches, **0** keys deleted |
| Language-coverage completeness | **C+** | 52 keys the running app defines are absent from the mount (inherited from a newer base, not deleted by us) |
| Deployment mechanism (total-file bind mount) | **D** | Mount ≠ running image revision ⇒ guaranteed silent breakage on every rebase |
| Base-revision selection | **D** | Rebased onto `develop@b6597f3b`; the runtime is **Zealot 6.2.2 / `4e60b233`** |
| Drift detection / observability | **D** | Nothing compares the mount to the running app; Rails degrades silently |
| Durability of the production asset | **D** | No upstream tracking, no off-box copy; one divergent file with no reconciliation loop |

---

## 0. What this repo is, and why it is graded as a delta

```
../zealot            (worktree) develop        b6597f3b  0 commits ahead of origin/develop  ← pure upstream clone
../zealot-en-locale  (worktree) en-locale-default 7d1f72e4  3 commits ahead of develop       ← first-party delta
```

| Commit | Author | Date | What it does |
|---|---|---|---|
| `2a1c8740` | goose-agent | 2026-12-20 | Adds 16 missing `activerecord.models.*` / `activerecord.attributes.*` keys |
| `d8e9c78a` | Amir Ziarati | 2026-12-20 | Fixes upstream English typos found by round-trip back-translation |
| `7d1f72e4` | Amir Ziarati | 2026-12-20 | Natural-phrasing rewrite of 186 strings (`+210 / −192` in one file) |

First-party lines are **not** subject to the "upstream clones are read-mostly" rule in
`../AGENTS.md` — the delta is the point of the directory. Everything below grades **the delta and
the contract around it**, not upstream Zealot code.

`../zealot` itself is reviewed as a **decision record** (§6): 0 local commits, clean tree,
last fetch 2026-12-20 20:56. No first-party delta ⇒ no full review, by design.

---

## 1. Headline finding (E1) — the mount is based on the wrong revision; 21 production strings are broken today

### Measured, live, in the running container

`e1` was verified three independent ways, which all converge on the **same 21 keys**:

1. **Static leaf-key diff** of the mounted file vs. the locale file baked into the running image.
2. **Static reference scan** of the image's own source (205 `.slim`, 217 `.rb`), resolving both
   absolute refs (`t('a.b.c')`) **and** Rails *lazy-lookup* refs (`t('.file')` ⇒ `view.path.file`).
3. **Runtime resolution** inside the live container:
   `docker exec zealot-deploy-zealot-1 … bin/rails runner 'I18n.translate!(k, raise: true)'`.

```
RESOLVED=2   MISSING=54      (all 56 drifted candidates)
MISSING **and** statically referenced with no default:  →  21 keys
```

The rendered symptom is the raw Rails placeholder, not an exception:

```
I18n.t("channels.show.upload_release")    ⇒  Translation missing: en.channels.show.upload_release
I18n.t("admin.database_analytics.title")  ⇒  Translation missing: en.admin.database_analytics.title
```

| # | Key | Referenced from (image source) | 6.2.2 string |
|---|---|---|---|
| 1 | `admin.database_analytics.title` | `app/views/layouts/_main_sidebar.html.slim:28` | Database analytics |
| 2 | `admin.backups.show.action` | `app/views/admin/backups/_job_inprocess.html.slim:10` | Action |
| 3 | `admin.settings.index.smtp_verify_failed` | `app/views/admin/settings/_setting.html.slim:18` | Verification failed |
| 4 | `admin.settings.index.smtp_verify_success` | `app/views/admin/settings/_setting.html.slim` | Verification successful |
| 5 | `admin.users.edit.api` | `app/views/admin/users/edit.html.slim:47` | API |
| 6 | `admin.users.edit.token` | `app/views/admin/users/edit.html.slim:50` | 密钥 *(upstream bug — Chinese leaked into `en`)* |
| 7 | `apps.index.not_found.title` | `app/views/apps/_empty_active_app.html.slim:4` | Not found app. |
| 8 | `apps.index.not_found.body_html` | `app/views/apps/_empty_active_app.html.slim` | Click the button … New app … |
| 9 | `apps.archives.index.not_found.title` | `app/views/apps/_empty_archived_app.html.slim` | Not found archived app |
| 10 | `apps.archives.index.not_found.body_html` | `app/views/apps/_empty_archived_app.html.slim` | You can archive app if … |
| 11 | `apps.show.not_found_channel_body_html` | `app/views/apps/_empty_channel.html.slim` | Not found any channel. … |
| 12 | `channels.show.upload_release` | `app/views/channels/_channel.html.slim:13` | Upload a release |
| 13 | `channels.show.empty_version_shortly` | `app/views/channels/_versions.html.slim` | Nothing |
| 14 | `debug_files.index.not_found.title` | `app/views/debug_files/index.html.slim` | Not found any debug file! |
| 15 | `debug_files.index.not_found.body_html` | `app/views/debug_files/index.html.slim` | Click the button … upload a debug file … |
| 16 | `releases.show.debug_file` | `app/views/releases/sidebar/_debug_file.html.slim:9` | `%{type} matched` |
| 17 | `releases.show.not_latest_release` | `app/views/releases/body/_new_release_callout.html.slim` | New release found! |
| 18 | `releases.show.view_latest_version` | `app/views/releases/body/_new_release_callout.html.slim:10` | The latest version |
| 19 | `releases.show.scan_qrcode_with_any_suppprted_app` | `app/views/releases/sidebar/_qrcode.html.slim` | Use your phone's camera to install it |
| 20 | `teardowns.show.developer_certs_list` | `app/views/teardowns/_signatures_v1_part.html.slim` | Developer Certificates (`%{count}`) |
| 21 | `teardowns.show.signature_unverified` | `app/views/teardowns/_signatures_v1_to_v3_part.html.slim:16` | Unverified (WIP) |

**Blast radius.** These are not edge strings. `#1` is the **admin sidebar entry for Database
analytics** — permanently visible to every admin. `#12`, `#17`, `#18`, `#19` sit on the
**channel and release pages**, i.e. the exact screens testers use to install builds — the same
screens the `zealot-launcher` product funnels users toward. `#16` and `#21` carry interpolation
arguments, so the failure is a visible `Translation missing:` line inside otherwise-correct copy.

Sign-in and dashboard render clean, which is exactly why this has gone unnoticed: no 500s, no
exception, no log line. Rails `I18n.t` without `raise: true` degrades to a placeholder string.

### Root cause

The compose file pins nothing (`docker-compose.yml:22`):

```yaml
image: ghcr.io/tryzealot/zealot:latest
```

The running container reports its own provenance:

```
ZEALOT_VCS_REF    = 4e60b23353286f654dbd0c6a24c50c7f25249323   # = tag 6.2.2, 2026-07-25
ZEALOT_BUILD_DATE = 2026-07-25T13:39:36.456Z
```

The locale file baked into that image is **byte-identical to `6.2.2`** (blob
`f03b0c796b05768f7307c7a79bf78a0fcd88ba98` — verified both by extracting from the container and by
`git rev-parse 6.2.2:config/locales/zealot/en.yml`).

But the branch was based on **`develop` @ `b6597f3b`** (upstream tip, 2026-12-15). That is
**1,018 commits and ~5 months of upstream history ahead** of the running binary
(`git rev-list --count 3cf2f74b..b6597f3b` = 1018, where `3cf2f74b` is develop's "feat: bump 6.2.2"
release commit — same `en.yml` blob as the image, `f03b0c79`, and same `edit.html.slim` blob) —
during which the locale file was touched by **37 commits**, including outright key renames.
Direct proof, the exact commit:

```
$ git log -S'api_token' 3cf2f74b..b6597f3b -- config/locales/zealot/en.yml
b4d8befe 2025-12-08 refactor(web): rewrite background jobs, database analytics, users page

-        api: API
-        token: 密钥
+        api_token: API Token
```

`b4d8befe` **is** an ancestor of `develop` (our base) and **is not** an ancestor of `6.2.2` (the
runtime). The rename landed between the deployed binary and the base we chose. Side note for
whoever does the rebase: upstream's release line and its `develop` share **no merge-base**
(`git merge-base 6.2.2 develop` exits 1) — the release history was grafted, so a plain
`git rebase` onto `6.2.2` is not possible; use `git rebase --onto 4e60b233` (or, simpler, just
backfill per A1 and stop rebasing).

| | Zealot 6.2.2 (running) | develop `b6597f3b` (our base) |
|---|---|---|
| View | `app/views/admin/users/edit.html.slim:47` → `t('admin.users.edit.api')`, `:50` → `t('admin.users.edit.token')` | `:59` → `t('admin.users.edit.api_token')` |
| Locale | `edit: { api: API, token: 密钥 }` | `edit: { api_token: API Token }` |

Our mount faithfully carries the **newer** spelling (`en.yml:42 api_token: API Token`) into an app
that only asks for the **older** spelling — so both keys break. The same shape of rename explains
every one of the 21 rows (e.g. `apps.index.not_found.*` became `apps.index.empty` / `no_match`
upstream; `smtp_verify_success`/`_failed` were restructured).

**Coverage numbers (logical keys; plural subtrees counted once), against the *runtime's* own base:**

| Set | Count |
|---|---|
| Our mounted file | **828** |
| Zealot 6.2.2 (what the running app actually defines) | **780** |
| Upstream `develop@b6597f3b` (what we based on) | **812** |
| Overlap ours ∩ 6.2.2 | 728 |
| **Defined by 6.2.2, absent from our mount** (we clobbered them) | **52** |
| Present in our mount, unknown to 6.2.2 (dead weight or not, never looked up) | 100 |
| Keys deleted by our 3 commits vs. our own base | **0** |

**This class of failure is not a one-off.** The mount is a *total file replacement* of a locale
belonging to a binary that is pinned to nothing. Every rebase of `en-locale-default` onto a newer
`develop`, and every `docker compose pull`, moves one side out from under the other. It is not a
question of *if* but of *how many strings* — and the failure mode is silent.

---

## 2. Findings

### E1 — Locale mount based on the wrong revision; 21 production strings render `Translation missing` (**High**, confirmed live)

Detail, method and the key-by-key table are in §1. Fix in §3 (A1–A3).

---

### E2 — `helpers.submit.*` button labels reduced from 21 keys to 10 (**Med**, confirmed live)

Upstream 6.2.2 defines per-model submit labels for `user`, `app`, `collaborator`, `scheme`,
`channel`, `release`, `web_hook`, `debug_file`, `setting`, `apple_key`, `apple_team`, `backup`,
`device` (21 keys). Our file (`en.yml:1245-1290`) keeps only `release`, `teardown`, `debug_file`,
`setting`, `apple_team`, `backup`, `device` — **10**. Missing from our mount:

```
helpers.submit.{user,app,collaborator,scheme,channel,web_hook,apple_key}.create
helpers.submit.{user,app,collaborator,scheme,channel,web_hook}.update
helpers.submit.backup.update
```

**Who removed them: upstream, not us.** They were not deleted by the first-party commits — they are
**commented out** in place at `en.yml:1247-1261` (`user`, `app`, `collaborator`, `scheme`,
`channel`), `:1264-1266` (`web_hook`) and `:1282-1290` (`apple_key`, `backup`, `apple_team`,
`device`), with the original wording preserved verbatim next to the keys we kept. Those comments are
already present in our base `b6597f3b` and trace to upstream:

```
$ git log -S'# web_hook:' 6.2.2..en-locale-default -- config/locales/zealot/en.yml
b87fe440 2025-12-09 icyleaf refactor(web): rewrite teardown pages
```

So upstream intentionally retired the per-model button labels **after** 6.2.2 in favour of the
generic `helpers.submit.create` fallback — and our file inherits that decision while the deployed
6.2.2 views still look the per-model keys up. **E2 is E1 again, one subtree over.** Two
consequences: (a) the fix is an uncomment, not a translation task — the strings are sitting right
there; (b) it should only be uncommented *if* A2 pins the stack at 6.2.2. If the stack later moves
forward, upstream's generic fallback is the intended behaviour and the comments are correct.
Restoring them on 6.2.2 and then upgrading would be churn.

Impact is bounded but real: the generic `helpers.submit.create` fallback *does* resolve (measured ⇒
`"Create %{model}"`), so buttons degrade to generic model-name copy rather than to
`Translation missing` — which is why nobody has reported a form button. Still, on 6.2.2 a "Create"
button that was meant to say "Create Backup", or an upload button that upstream rendered as
"Upload", is a product-copy regression visible on every create/edit form in the admin. Where our
kept keys improve on 6.2.2 (`release.create`: ours `Upload App` vs 6.2.2 `Upload`) keep ours.

---

### E3 — No drift detection between the mount and the running app (**High**, systemic)

Nothing in this repo, in `../zealot-deploy/`, or in any cron compares the mounted file to the
locale set the running container actually uses. There is no `make verify`, no CI, no smoke test
that fetches a page and greps for `Translation missing`. The one human-visible signal (broken
admin copy) was discovered only by this review, by hand.

The mount being `:ro` also means the container cannot tell anyone: a missing translation is
indistinguishable from a working one at the HTTP layer.

---

### E4 — The file is mounted into production but has no upstream tracking or off-box copy (**Med**, durability)

```
$ git branch -vv | grep en-locale-default
* en-locale-default 7d1f72e4 Improve English localization quality: ...      # ← no [origin/...]
$ git ls-remote --heads origin en-locale-default
(empty)
```

No upstream configured, branch never pushed (and it must *not* be pushed to
`github.com/tryzealot/zealot` — that is someone else's repository). So the production English UI
for a distribution platform exists in exactly one place on one machine, with no backup
(`../zealot-deploy` review finding **Z1**: this stack has no backups at all), and no reconciliation
path against the upstream it patches. A disk failure loses the localization *and* the releases.

---

### E5 — Dead locale content that would mislead the moment the stack moves up (**Low**)

`en.yml:2` carries
`announcement: Version 7.0 introduces a brand new theme, with more exciting features in development!`
and `donate` sits alongside it. Neither key exists at 6.2.2, and — checked in the extracted image
source — **nothing in the running build renders either one**: there is no
`app/views/layouts/_announcement_bar.html.slim` at 6.2.2 and no `t('donate')` in its views. So today
they are inert: they resolve if you ask (`I18n.t("announcement")` returns the string), but no screen
asks. They are part of the 100 keys our mount carries that the runtime never looks up.

Why it still matters: those views exist at our base (`b6597f3b:app/views/layouts/_announcement_bar.html.slim:3`
→ `t('announcement')`, rendered from `application.html.slim:25`). The instant the stack moves to a
build newer than 6.2.2 — which the unpinned `:latest` makes likely without anyone deciding to — this
string starts rendering a **"Version 7.0" banner on a 6.x install**. Same class as E1 seen from the
other side: the mount and the binary are different products, and the mount carries the newer
product's voice.

---

### E6 — Repo topology is undiscoverable from the directory itself (**Low**)

From inside `zealot-en-locale/` nothing states that this is a linked **worktree** of `../zealot`
(`.git` is a gitfile, `git dir = ../zealot/.git/worktrees/zealot-en-locale`), that exactly one file
is first-party, or that a container bind-mounts it read-only. A reader reasonably mistakes it for an
independent fork of Zealot — the mistake that produced E1. `../AGENTS.md` documents `zealot/` and
`zealot-en-locale/` as two "clones of the same upstream repo" and does **not** mention the mount at
all, even though it is production config.

---

### E7 — Positive: the edit discipline is genuinely good (recorded so it is not lost in a rebase)

Verified programmatically against the branch base:

- **0 keys deleted** vs `b6597f3b` — the rewrite only restyles and adds.
- **0 interpolation mismatches across 169 changed strings** — no `%{...}` placeholder renamed,
  added, or dropped. This is the single most dangerous failure mode of a bulk phrasing rewrite
  (a renamed placeholder raises `I18n::InvalidInterpolation` at request time) and it was avoided.
- **16 well-chosen additions** (`activerecord.models.*`, `activerecord.attributes.*`), and they
  have **live measurable effect** in the running app today:
  `App.model_name.human ⇒ "App"`, `Backup.model_name.human ⇒ "Backup"`,
  `Release.human_attribute_name(:file) ⇒ "App file"`, `WebHook.human_attribute_name(:url) ⇒ "Web hook URL"`.
- YAML valid, single top-level `en:` key (matches the file it replaces), 1,297 lines.
- 18 upstream typos fixed, including a real one this review hit: 6.2.2 ships
  `admin.users.edit.token: 密钥` — Chinese inside the English locale (row 6 of §1).

The 21 broken strings are **not** caused by this editing work. They are caused by the base-revision
and deployment contract around it (E1, A1).

---

## 3. Recommended actions, in priority order

**A1 — Stop the bleeding: backfill the 21 keys from 6.2.2 (10 minutes, fixes production today).**
Do not rebase. Add the missing keys to the *current* branch, taking wording from the running
version, keeping our improvements where the key exists:

```sh
git -C ../zealot show 6.2.2:config/locales/zealot/en.yml   # source of the 52 drifted keys
```

Restore all 52 keys 6.2.2 defines that our mount lacks — the §1 table is the 21 that are statically
referenced, the other 31 are cheap insurance. **14 of the 52 are the E2 `helpers.submit.*` keys and
are already present as comments in `en.yml:1247-1290`**, so those 14 are uncomment operations, not
new translations; the 7 non-commented keys in that subtree are ours and are improvements over 6.2.2
(`Upload App` beats `Upload`) — keep them. Then re-run the §4 probe and require **0 missing**. Because the container mounts
this path `:ro`, a Rails reload picks it up — no image rebuild, no compose change.

**A2 — Pin the image to the revision the locale file is based on (removes the whole failure class).**

```yaml
# ../zealot-deploy/docker-compose.yml:22
image: ghcr.io/tryzealot/zealot@sha256:72e80a1823aa09c213b9e29752042166dd8f689a511bb55bfde079a57a6764de  # 6.2.2 / 4e60b233
```

This is also `../zealot-deploy` review finding **Z2**; the two are one change. Pinning to
**6.2.2 / `4e60b233`** makes the correct base revision for this branch a fact in the repo, not an
archaeological exercise.

**A3 — Add a drift gate and wire it into the deploy path (kills E3).** ~15 lines, and every step of
it is exactly what produced §1 today. Note the trap the naive version falls into: reading
`/app/config/locales/zealot/en.yml` *inside* the container returns the **mount**, not the image copy,
so "walk the file the app loads, check it resolves" passes trivially and proves nothing. The
reference set has to come out of the image.

```sh
#!/usr/bin/env bash
# check-locale.sh — fail if the mounted locale breaks any key the pinned image defines.
set -euo pipefail
C=zealot-deploy-zealot-1; LOC=config/locales/zealot/en.yml
mkdir -p /tmp/goose-temp
docker run --rm --entrypoint cat "$(docker inspect -f '{{.Config.Image}}' "$C")" "/app/$LOC" \
  > /tmp/goose-temp/img_en.yml
docker cp /tmp/goose-temp/img_en.yml "$C:/tmp/img_en.yml"
docker cp check.rb "$C:/tmp/check.rb"
docker exec "$C" sh -c 'cd /app && RAILS_ENV=production bin/rails runner /tmp/check.rb'
# /tmp/check.rb (copy alongside the script):
#   keys=[]; walk=->(h,p){h.each{|k,v| kk=p.empty? ? k.to_s : "#{p}.#{k}"
#     v.is_a?(Hash) ? walk.(v,kk) : keys<<kk}}
#   walk.(YAML.load_file('/tmp/img_en.yml')['en'],'')
#   bad=keys.reject{|k| I18n.exists?(k)}
#   puts "checked=#{keys.size} missing=#{bad.size}"
#   bad.first(40){|k| puts "  MISSING #{k}"}; exit(bad.empty? ? 0 : 1)
```

Run it **after** `docker compose up` and **before** declaring a deploy good, and again in CI whenever
this branch changes. Today it would print `checked=780 missing=52` and exit 1.

Cheapest possible variant — good enough to catch the next occurrence before a human does:

```sh
curl -sk https://127.0.0.1:8444/ -H 'Host: zealot.setarekavir.online' | grep -c 'translation missing'
```

**A4 — Make the mount additive instead of total, or stop overriding at all.** Two sound end-states:

- *Additive:* mount an overlay file at `config/locales/<something>_en.yml` rather than overwriting
  upstream's, and let Rails' own load order merge it. **Measure before relying on this** — Rails
  loads `config/locales/*` in glob (lexical) order, so with the plain file-load path a *later* file
  wins and an overlay named after upstream's convention would lose to it; Zealot's boot may differ.
  The robust form is an initializer (`config.i18n.load_path.unshift(...)` or an explicit
  `I18n.backend.load_translations` of upstream-then-overlay) — which requires either building an
  image or bind-mounting `config/initializers/`, and that is a real decision, not a one-liner.
- *Stop overriding:* if the deployment moves to a pinned release whose English is acceptable,
  delete the mount and the branch. A total-file override of vendored behaviour is the fragile
  option; it should be a deliberate choice, documented, not the default.

**A5 — Track the asset durably.** `git push` `en-locale-default` to a **first-party** remote (a
private repo of ours, not `tryzealot/zealot`), or at minimum include it in whatever backup A1/Z1
establishes. A production config file with one copy on one disk is an incident waiting for a disk.

**A6 — Remove or correct `announcement` (`en.yml:2`) and `donate`** for a 6.2.2 deployment (E5),
and state the target version explicitly so they can be reinstated when the stack actually moves.

**A7 — Document the topology (E6).** A short `AGENTS.md` here: worktree of `../zealot`; one
first-party path; `:ro`-mounted into `zealot-deploy` at `docker-compose.yml:44`; **base revision
must equal the pinned image**; run A3 before deploying. Also record the correct upstream base
explicitly (`git rebase --onto 4e60b233` when rebasing), because the current implicit base is what
caused E1.

---

## 4. Verification / reproduction commands

```sh
# 0. Topology: this is a worktree, one file is ours
git -C . rev-parse --absolute-git-dir          # → ../zealot/.git/worktrees/zealot-en-locale
git -C ../zealot worktree list
git diff --name-only b6597f3b HEAD             # → config/locales/zealot/en.yml   (only)

# 1. What revision is actually running
docker exec zealot-deploy-zealot-1 printenv ZEALOT_VCS_REF ZEALOT_BUILD_DATE
#   4e60b23… (= tag 6.2.2) / 2026-07-25
docker run --rm --entrypoint cat ghcr.io/tryzealot/zealot:latest \
  /app/config/locales/zealot/en.yml | git hash-object --stdin
#   f03b0c796b05768f7307c7a79bf78a0fcd88ba98 == git rev-parse 6.2.2:config/locales/zealot/en.yml

# 2. Which keys does the running app define that our mount lacks?  (→ 52)
#    see /tmp/goose-temp/final_numbers.txt for the leaf-diff script

# 3. Which of those does the running app actually LOOK UP, with no default:?  (→ 21)
#    absolute t('a.b') + lazy t('.c') resolved against views/<path>.<key>

# 4. Runtime truth, in the live container
docker exec zealot-deploy-zealot-1 sh -c "cd /app && RAILS_ENV=production bin/rails runner '
  %w[channels.show.upload_release admin.database_analytics.title
     releases.show.view_latest_version admin.users.edit.api].each do |k|
    print format(\"%-42s %s\n\", k, (I18n.translate!(k, raise: true) rescue \"MISSING\"))
  end'"
#  channels.show.upload_release               MISSING
#  admin.database_analytics.title             MISSING
#  releases.show.view_latest_version          MISSING
#  admin.users.edit.api                       MISSING

# 5. Our additions do have live effect
docker exec zealot-deploy-zealot-1 sh -c "cd /app && RAILS_ENV=production \
  bin/rails runner 'puts App.model_name.human; puts Release.human_attribute_name(:file)'"
#  App / App file

# 6. HTTP-level smoke check (read-only)
curl -sk https://127.0.0.1:8444/ -H 'Host: zealot.setarekavir.online' | grep -ci 'translation missing'
```

**Methodology note (why an earlier count was wrong, recorded so it isn't repeated).** A first pass
over the 56 drifted keys reported "23 statically referenced, all without `default:`". Two
corrections were required, both of which change the answer:

1. **Plural subtrees are one logical key.** `releases.show.devices` and
   `teardowns.show.capabilities` looked missing under a naive leaf expansion but resolve live — our
   file carries proper `{one, other}` subtrees. Counting subtrees once fixes both directions of the
   diff (ours 828, 6.2.2 780).
2. **Rails lazy lookups are invisible to absolute-key grepping.** `t('.file')` inside
   `views/teardowns/new.html.slim` resolves to `teardowns.new.file` and appears nowhere as a
   literal. A correct reference scan must handle both forms — otherwise real breakage is invisible.
   With both forms scanned, static analysis and the runtime probe agree exactly: **21**.

---

## 5. Risk analysis

**R1 — Silent, unbounded, and already fired.** No error, no exception, no log line, no healthcheck
signal: `I18n.t` returns a placeholder string. The only observable is a human noticing ugly copy.
21 strings are broken *right now* on admin and install screens. The mechanism re-arms on every
`docker compose pull` and every rebase of this branch — each one silently adds or loses keys.

**R2 — The install path is where the damage landed.** `channels.show.upload_release`,
`releases.show.view_latest_version`, `releases.show.not_latest_release`,
`scan_qrcode_with_any_suppprted_app` are the strings a beta tester reads while installing an app.
This is the user-visible surface of the whole appstore group and the funnel the `zealot-launcher`
product depends on. Broken copy there erodes trust in an internal distribution tool precisely at
the moment of install.

**R3 — Interlock with unpinned `:latest` (deploy Z2).** `image: :latest` means the next
`docker compose up -d` can silently swap the binary to a newer Zealot whose view-layer key names
differ again — while our `:ro` locale mount keeps asserting the old/new contract. The 21 broken
keys become N different broken keys with no change anyone authored. Locale mount and image pin
**must** move together, in one commit; today they are in two places that never talk.

**R4 — Single-copy production asset.** No upstream, no off-box copy, no backups on this stack
(deploy **Z1**). Losing this file reverts the entire English UI of the distribution platform —
including 18 typo fixes and the upstream `密钥` bug — to upstream defaults, and nobody would notice
until someone compares.

**R5 — Interpolation risk is currently zero, but unprotected.** E7 shows the rewrite preserved all
placeholders; nothing *enforces* that on the next pass. A broken `%{...}` raises
`I18n::InvalidInterpolation` at request time (a 500, not a placeholder) — strictly worse than E1,
and reachable by the same kind of hand edit. A1's probe plus a placeholder-parity check is the whole
guard.

**R6 — Process asymmetry worth naming.** The most fragile thing in this group is a 1,297-line YAML
file mounted into an unpinned third-party container: high blast radius, zero test coverage, zero
review gate, and no ownership note. Meanwhile the launcher repo (its own review) is graded for the
absence of the same class of guard. The cheap fix (A3) buys more safety here per line than anything
except fixing the 21 keys (A1).

---

## 6. Decision record — `../zealot` (vendored upstream clone)

- **Decision: reviewed as a decision record; no full review. Confirmed correct.**
- Evidence: branch `develop` at `b6597f3b`, `git rev-list --count origin/develop..develop` = **0**,
  `git status --porcelain` empty, last fetch 2026-12-20 20:56. It is a pure mirror used (a) as the
  upstream reference for the locale branch and (b) — inadvertently — as the *host repository* of the
  `en-locale-default` worktree.
- Consequences of that second role, which should be stated somewhere (`../AGENTS.md` currently
  says only "second clone of the same upstream repo"): deleting or pruning `../zealot` destroys the
  branch that carries the production English UI. `git worktree list` from `../zealot` is the only
  place this relationship is visible.
- Re-review trigger: any local commit appearing on `develop`, or the clone being used as anything
  other than a read-only reference.

---

## Files reviewed

**This repo (`zealot-en-locale`)** — first-party delta, all 3 commits:
`config/locales/zealot/en.yml` (1,297 lines; read in full; diffed against both `6.2.2` and
`b6597f3b` with interpolation-parity and key-deletion checks) · git metadata (`worktree list`,
`branch -vv`, `ls-remote`, `rev-list`, `merge-base`, `log --find-object`, blob hashes).

**Cross-referenced (read-only, for the contract around the mount):**
`../zealot-deploy/docker-compose.yml` (image line 22, env 29-35, ports 37-38, mount line 44) ·
running container env (`ZEALOT_VCS_REF`, `ZEALOT_BUILD_DATE`, `DEFAULT_LOCALE=en`) · image source
extracted to a scratch dir: 205 `app/views/**/*.slim`, 217 `.rb` (reference scan + `default:`
checks) · image `config/locales/` (`en.yml`, `zh-CN.yml`, `api.en.yml`, `api.zh-CN.yml`) ·
`config/application.rb:33-41` (locale selection, `available_locales`, `fallbacks`) ·
tags `6.2.2` / `develop@b6597f3b` from `../zealot` · `../AGENTS.md` (routing + hard rules).

**Not modified.** No files in this repo were changed. Review artefacts (scratch diffs, probe
scripts, extracted image source) live under `/tmp/goose-temp/`. No sudo used (Tier-1 §6). No
container restarted, rebound, or updated; live probes were read-only `bin/rails runner`
`I18n.translate!` / `I18n.t` queries, plus `docker run` of the image in a throwaway container.

**Related reviews in this group:**
`../zealot-launcher/STAFF_ENGINEERING_REVIEW_2026-12-29.md` (finding **D4** points here) ·
`../zealot-deploy/STAFF_ENGINEERING_REVIEW_2026-12-29.md` (finding **Z2/E1** = the unpinned image
half of this finding).
