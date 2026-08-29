# Option card — Widget template and procedure

The option card is how sentence choices look in card mode: a real inline diff (struck-through deletions, highlighted insertions), which Kimi chat markdown cannot render. The card is **display-only** — never put buttons, forms, or any input control in it. The author's choice always comes back as a chat reply; that is what keeps free-text steering working.

## Procedure

1. **Create once per session**, before the first sentence choice: `Widget.create` with a title like "Paper revision options" (localize to the author's chat language) and a short description. No `slots`, no `events` — this is a static Widget; it needs no Binding or Automation.
2. **Per sentence**: fill the template below with the current sentence's data, write the complete document to the widget's `workspaceRoot/index.html`, call `Widget.validate`, then `Widget.show`. Repeat for every new choice — one widget, re-shown each time.
3. If `Widget.show` returns `no_surface_context`, fall back to plain-text mode for the rest of the session and tell the author once.
4. On finishing, you may write one final summary card (sentences reviewed / edited / kept, path to the PDF) instead of leaving a stale mid-loop card.

## Filling rules

- Write the card's visible copy in the author's conversation language (labels below are Chinese; swap for English when the author chats in English).
- Set `<html lang>` to the author's chat language.
- Every candidate is a **complete sentence**, shown as an inline diff against the original: wrap deleted spans in `<del>`, inserted spans in `<ins>`. For a Bold merge, diff against both original sentences and note the merge (`合并 S013`).
- Keep math, `\cite{}`, `\ref{}`, and labels verbatim inside the sentence text; escape only HTML specials (`&`, `<`, `>`).
- The dimmed context lines show the previous and next sentence; omit a context line at paragraph boundaries when there is none.
- Include the **保持原句 / Keep original** block whenever the original is defensible, with the full unchanged sentence.
- Keep the footer line — it is the author's reminder that the answer goes in chat.
- Do not add page backgrounds, buttons, or extra chrome. Spacing, radius, and color values come from the runtime tokens as written — do not hardcode replacements.

## Template

```html
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="utf-8">
<style>
html,body{margin:0;padding:0;background:transparent}
.card{font-family:var(--kimi-font-sans);color:var(--kimi-color-text-primary);padding-block-start:var(--kimi-space-4);padding-inline:var(--kimi-space-4);padding-block-end:var(--kimi-space-4)}
button,input,select,textarea{font:inherit}
.head{display:flex;align-items:baseline;gap:var(--kimi-space-2)}
.sid{font-family:var(--kimi-font-mono);font-size:12px;color:var(--kimi-color-text-secondary)}
.sec,.prog{font-size:12px;color:var(--kimi-color-text-tertiary)}
.prog{margin-inline-start:auto;font-variant-numeric:tabular-nums}
.ctx{font-size:14px;line-height:22px;color:var(--kimi-color-text-tertiary);margin-block-start:var(--kimi-space-3)}
.block{margin-block-start:var(--kimi-space-4)}
.label{font-size:12px;color:var(--kimi-color-text-tertiary);margin-block-end:var(--kimi-space-1)}
.sent{font-size:16px;line-height:24px}
.opt{margin-block-start:var(--kimi-space-3);padding:var(--kimi-space-3);border:0.5px solid var(--kimi-color-border);border-radius:var(--kimi-radius-panel)}
.opt-head{display:flex;align-items:baseline;gap:var(--kimi-space-2);margin-block-end:var(--kimi-space-1)}
.tag{font-size:12px;font-weight:500}
.note{font-size:12px;color:var(--kimi-color-text-tertiary)}
del{text-decoration:line-through;color:var(--kimi-color-danger);background:color-mix(in srgb,var(--kimi-color-danger) 10%,transparent);border-radius:var(--kimi-radius-small);padding-inline:1px}
ins{text-decoration:none;font-weight:500;color:var(--kimi-color-positive);background:color-mix(in srgb,var(--kimi-color-positive) 12%,transparent);border-radius:var(--kimi-radius-small);padding-inline:1px}
.foot{margin-block-start:var(--kimi-space-4);font-size:12px;color:var(--kimi-color-text-tertiary)}
</style>
</head>
<body>
<div class="card">
  <div class="head"><span class="sid">S012</span><span class="sec">Introduction</span><span class="prog">12 / 140</span></div>
  <div class="ctx">Previous sentence, dimmed, for flow context.</div>
  <div class="block">
    <div class="label">原句</div>
    <div class="sent">It is important to note that the results were significantly improved.</div>
  </div>
  <div class="opt">
    <div class="opt-head"><span class="tag">A · Light</span><span class="note">去填充开头</span></div>
    <div class="sent"><del>It is important to note that the</del> <ins>The</ins> results were significantly improved.</div>
  </div>
  <div class="opt">
    <div class="opt-head"><span class="tag">B · Medium</span><span class="note">去填充；“significantly”换成具体数字</span></div>
    <div class="sent"><del>It is important to note that the</del> <ins>The</ins> results <del>were significantly improved</del> <ins>improved by 23%</ins>.</div>
  </div>
  <div class="opt">
    <div class="opt-head"><span class="tag">C · Bold</span><span class="note">与下一句合并，重组为因果句</span></div>
    <div class="sent"><del>It is important to note that the</del> <ins>The</ins> results <del>were significantly improved</del> <ins>improved by 23% after annealing</ins>.</div>
  </div>
  <div class="opt">
    <div class="opt-head"><span class="tag">保持原句</span><span class="note">改动：无</span></div>
    <div class="sent">It is important to note that the results were significantly improved.</div>
  </div>
  <div class="ctx">Next sentence, dimmed, for flow context.</div>
  <div class="foot">在对话里回复 A / B / C / 保持原句，或直接写下你自己的版本或指示。</div>
</div>
</body>
</html>
```
