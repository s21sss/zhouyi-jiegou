# zhouyi-jiegou

**周易结构** — 由《周易》（易经）经传生成的结构化 Agent 技能：把六十四卦与十翼变成一套判断处境、阶段与进退的工具，读完一本书可直接产出结构化笔记。

（仓库名 `zhouyi-jiegou` 为拼音，「结构」二字对应 skill 名；下文为完整英文说明。）

---

An Agent Skill generated from *《周易》（易经）* by 佚名（传统归于伏羲画卦、文王系辞、孔子作十翼） with [book-to-skill](https://github.com/virgiliojr94/book-to-skill).

The skill turns the sixty-four hexagrams, their 卦爻辞, and the 十翼 into a working judgment toolkit: nineteen front-loaded frameworks (吉 as a conditional, 无咎 as the real target, six-line stage positioning, the "物不可以终X" expiry rule, 蛊's three handling tiers, 遯's five exit tiers, 革's change sequence), twelve reusable decision patterns, a 64-hexagram lookup table, a glossary of 71 terms, and a five-layer note template for turning a finished book into structured notes.

All content is synthesized summary, commentary, and restructuring. Original wording appears only as short citation anchors (a phrase or a line); no chapter or section of the source is reproduced in full.

## Install

```
npx skills add https://github.com/s21sss/zhouyi-jiegou --skill zhouyi-jiegou
```

Or clone into any Agent Skills root:

```
git clone https://github.com/s21sss/zhouyi-jiegou ~/.agents/skills/zhouyi-jiegou
```

## Contents

| File | What it holds |
|---|---|
| `SKILL.md` | 19 core frameworks, chapter index, topic index, scope & limits |
| `chapters/ch01…ch12` | 8 chapters over the 64 hexagrams (8 hexagrams each) + 4 chapters over 系辞上/下、说卦、序卦·杂卦 |
| `hexagram-index.md` | 64-hexagram quick table: trigrams, one-line characterization, key action, back-reference |
| `notes-template.md` | five-layer structured note template (structure → concepts → rules → failure cases → actions) |
| `patterns.md` | 12 reusable judgment methods with when / how / trade-off |
| `cheatsheet.md` | decision tree, six-line quick table, four types of 凶, thresholds |
| `glossary.md` | 71 terms and images with definitions |
| `provenance.json` | source sha256 and generator version |

## Notes

- Generated on 2026-12-04 with book-to-skill 2.1.0, extraction mode `text`.
- The source PDF carries OCR errors (e.g. 见龙再田 for 见龙在田, 大明始终 for 大明终始). Chapter files use the standard readings throughout.
- Scope: the classic text and its ten wings. No divination practice, 纳甲, 梅花易数, or fortune-telling.

## Versioning

Rules this repository follows for released tags:

1. **A published tag is immutable.** Once a tag has been announced, its commit is frozen. Do not delete, re-create, or force-move it — anyone who pinned `@v1.0.0` would otherwise pull different bytes from the same version number on different days.
2. **Content changes ship as a new version.** Corrections, added chapters, and wording fixes go into a fresh patch or minor tag (`v1.0.1`, `v1.1.0`). Moving an existing tag is reserved for the case where the release has not yet been announced and nothing can depend on it.
3. **A tag must contain its own release notes.** `RELEASE-NOTES.md` lives at the tagged commit, so the source archive and the changelog never diverge.
4. **Announce after the tag is final.** Publish the Release only once the tag points at the commit you intend to ship.

Exception on record: `v1.0.0` was moved twice on 2026-12-05 (`57366bb` → `4a04277` → `f8a98f9`) before its Release was published, to fold in a wording fix and `RELEASE-NOTES.md` itself. No external pin existed at the time. This is the last case of a moved tag in this repository.

## License

The skill text is offered for study and reference. 《周易》 itself is a public-domain classic; this repository contains only derived summaries.