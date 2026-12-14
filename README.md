# dsh-locale-vi

Vietnamese language pack for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`).

Adds **Tiếng Việt** to the DSH Web UI language picker and ships a Vietnamese dictionary for every
client plugin that publishes English strings through `ctx.locale`.

| | |
|---|---|
| Languages added | `vi` (fallback `en`) |
| Namespaces | **96** |
| Translated keys | **6,421** |
| Source strings | ~170,000 characters of English |
| Dependencies | none |
| Host code | optional: the `/vi-sync` command (re-scans installed plugins for new English strings) |

## Changelog

- **0.4.0** — coverage for DSH **0.3.0-rc.2**: 2,037 new strings across 20 namespaces — 346
  Command Code strings (`settings.commandcode`, `panel.commandcode` from the bundled
  `@mars-sea/dsh-commandcode-provider` 0.20.1) and 1,691 strings in 18 namespaces that were already
  installed but skipped by the old extractor: `forgePanel` (695), `liveshare` (226), `stats` (178),
  `voice-input` (142), `cuaActions` + `cuaPermissions` (138), `deepseekChatImport` (56),
  `session-inspector` (52), `common` (41), `cotTranslation` (32), `inspectorSettings` (30),
  `remoteConnection` (30), `sessionAutoResume` (26), `session-log-download` (14),
  `inspectorLauncher` + `inspectorPanel` (21), `appCast` (9), `messageQuotes` (1). 96 namespaces,
  6,421 keys in total. `/vi-sync` fixed for the new desktop build: Electron's patched `fs` treats
  `app.asar` as a virtual directory, so the old raw `open()` returned ENOENT and the command reported
  "no UI bundles readable". The scanner now reads the archive through `original-fs` (falling back
  to the plain `fs` on Node), finds every `/lib/client*.js` bundle that registers locale strings
  (including scoped packages and profile siblings), and resolves the profile from
  `DSH_PROFILE_DIR` / `DSH_HOME` / `USERPROFILE`.
- **0.3.2** — terminology: *agent* is now translated consistently as **"tác nhân"** (126 keys:
  *agent* → "tác nhân", *subagent* → "tác nhân con", *agent loop* → "vòng lặp tác nhân",
  *agent team* → "tác nhân làm việc nhóm", *agent preset* → "bộ thiết lập sẵn cho tác nhân").
  "Tác nhân" is the established Vietnamese AI-textbook term for an autonomous acting entity
  (cf. 智能体 in Chinese), unlike "đại lý" (commercial agent) or "trợ lý" (assistant). The literal
  tool name `subagent` and code identifiers are left untouched. No new keys: still 76 namespaces,
  4,384 keys.
- **0.3.1** — coverage for DSH **0.3.0-rc.1**: 478 new strings translated against both the English
  and the Chinese source (the Chinese text resolves several ambiguous English UI strings), including
  the eight namespaces the new build adds — `connectors`, `slotInspector`, `sessionPanel`,
  `desktopOffice`, `read-aloud`, `execHost`, `sidebarSourcePreview`, `connectorAccount` — 76
  namespaces, 4,384 keys in total. A review pass over the old dictionary fixed the `nightly` update
  channel mislabelled "Development", a missing `{path}` placeholder in `settings.webSearch`, an
  explanatory sentence that exists only in Vietnamese in `countHint`, the `Huỷ`/`Hủy` diacritic
  inconsistency (18 keys), the opaque "ngắt dòng" for *line wrap* (now "xuống dòng tự động"), and
  the elliptical "Bị chặn bởi phụ thuộc" (now "…bởi các phụ thuộc").
- **0.3.0** — `/vi-sync` actually works again on current desktop builds: electron-builder now
  stores asar `offset` values as decimal *strings*, and the scanner only accepted numbers, so it
  read **zero** bundles out of `app.asar` and reported "already complete" while the UI stayed
  English. The scanner now accepts both shapes; re-scanning a 2026-11 install added the
  `agent-team`, `creationRecommendations`, `pluginRecommendations`, `actionCards`, `fileActions`
  and `sidebarDocumentPreview` namespaces plus new keys across `pluginManager`, `settings.*`,
  `conversation`, `chat` and others — 429 new strings, 68 namespaces, 3,906 keys in total.
- **0.2.0** — extraction rewrite: bundles that write dictionary keys as bare identifiers
  (`nav: "Built-in plugins"`) were skipped by 0.1.0, which left Settings, Plugin Manager,
  Model settings, Account, Shortcuts, Schedule and the sidebar panels in English. 32 new
  namespaces (settings.*, pluginManager, pluginMarket, shortcuts, schedule.manager,
  sidebar*, permission.*, …) and 1,123 new keys are now covered; `/vi-sync` uses the same
  parser, so future bundles resolve correctly.
- **0.1.0** — first release: 29 namespaces, 2,354 keys.

## Install

```sh
dsh plugin --profile <profile> add github:thanhvinh0265-art/dsh-locale-vi
```

Or, on a desktop build, install it from the app's own **Settings → Plugins** page and reload the page.
Then open **Settings → Language → Tiếng Việt**.

## How it works

DSH's client locale service has a language-pack API. This package uses two calls and nothing else:

```js
ctx.locale.addLanguage({ id: 'vi', label: 'Tiếng Việt', fallback: 'en' });
ctx.locale.register(namespace, 'vi', dictionary);   // one call per namespace
```

It never patches, forks, or rewrites DSH source. Every registration is disposed in the plugin's
`ctx.effect` clean-up, so disabling the bundle restores the previous language list.

Translation lookup walks the fallback chain (`vi` → `en` → `common` → the key itself), so a string
added upstream after this release renders in English instead of showing a raw key, and nothing breaks
when a plugin renames a namespace.

## Coverage and limits

Translated: `chat`, `conversation`, `trajectory`, `workspace`, `dsh-context` (706 keys),
`dsh-pdf-mineru`, `dsh-deepseek-usage`, `subagent`, `job`, `plan`, `goal`, `skill`, `feedback`,
`command`, `model`, `cordis`, `sidebar*`, `open-in-app`, `deliverables`, `schedule.catalog`,
`settings.theme`, `settings.locale`.

Not translated, by design of the mechanism: plugins that hard-code English and publish no dictionary,
the shell strings in DSH's own frontend bundle, and everything on the Host side (tool descriptions,
system prompt, command output, logs).

## Maintenance

When DSH or a plugin updates, new keys appear in English. Refresh the corpus and see what changed:

```sh
python extract_locale.py && python split_en.py
python sync_vi.py            # lists new keys and writes pending/<ns>.json
python build_client.py       # regenerates client.js from vi/*.json
node test_client.mjs         # dry-run: registers 29 namespaces in a stub ctx
```

A missing key is never an error — it falls back to English.

## Refresh without a rebuild: `/vi-sync`

You do not have to run the Python pipeline above. After installing a plugin (or updating DSH) and
seeing English strings, type this in the chat composer:

```
/vi-sync
```

The Host half re-scans every installed client bundle, diffs it against `locale/dict.json`, and
translates only the missing strings through DSH's own `translator` service using its **anonymous
Google/Bing route** — no API key, no DeepSeek tokens, no per-user cost. It then rewrites
`locale/dict.json` and the `VI-DICTS-BEGIN … VI-DICTS-END` block of `client.js`; press `Ctrl+R`
and the new strings are Vietnamese.

Limits: up to 250 new strings per run, four translations in flight, and it needs the Host to expose
a `translator` service with an anonymous provider (the desktop build does). A machine without it
keeps the shipped dictionary and simply reports that it cannot translate.

## License

MIT.

---

## Tiếng Việt

Gói ngôn ngữ tiếng Việt cho DeepSeek Harness: thêm **Tiếng Việt** vào menu chọn ngôn ngữ của giao diện
Web và nạp từ điển cho mọi plugin client có phát hành chuỗi tiếng Anh qua `ctx.locale`.

**6.421 khoá / 96 namespace / ~170.000 ký tự nguồn** đã dịch, gồm trọn bộ `dsh-context` (706 khoá).

Cài: làm theo **Settings → Plugins** của app, hoặc `dsh plugin --profile <profile> add dsh-locale-vi`,
rồi tải lại trang và chọn **Cài đặt → Ngôn ngữ → Tiếng Việt**.

Khoá nào chưa dịch sẽ hiện tiếng Anh — không lỗi, không vỡ giao diện.

**Khi có chuỗi tiếng Anh mới** (DSH cập nhật, hoặc vừa cài thêm plugin): gõ `/vi-sync` trong ô chat.
Host half sẽ tự quét các plugin đang cài, tìm khoá còn thiếu, gọi dịch vụ dịch của chính DSH (route
Google/Bing miễn phí, **không cần API key, không tốn tiền**) rồi ghi lại từ điển; bấm `Ctrl+R` là xong.
Mỗi lượt tối đa 250 chuỗi.

Giấy phép MIT.
