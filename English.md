# Imperial Senate (English)

**Your AI tools as a Roman Senate**: one vendor drafts the plan, another reviews it, the magistrates work in parallel, an audit checks the result, and nothing is merged until you seal it. Every decree runs on its own isolated git branch.

## Quick start

```bash
dsh plugin --profile desktop add dsh-sansheng-liubu
```

Restart [DeepSeek Harness](https://dshbase.com/zh/plugins/), open the Senate from the sidebar, write what you want done and press **Enter**. DSH alone can fill every office; add Claude Code or Codex under **Offices → Cohort → ＋ Add a tool** for a real second opinion, then press **✦ Recommend** under **Offices → Offices**.

## Pages

The wiki is written in Chinese first. In English:

- **[Live demo](https://shilaoban666.github.io/dsh-imperial-court/preview.html?lang=en)**: the real interface on demo data, no install
- **[README](https://github.com/shilaoban666/dsh-imperial-court/blob/master/README.en.md)** and **[Guide](https://github.com/shilaoban666/dsh-imperial-court/blob/master/docs/GUIDE.en.md)**: features, settings and design
- **[Discussions](https://github.com/shilaoban666/dsh-imperial-court/discussions)**: questions and ideas in English are welcome

## Troubleshooting in brief

| Symptom | What to do |
|---|---|
| Probe says a CLI is missing | Check `where`/`which`; restart DSH after installing; or set an absolute path on the Cohort card |
| Signed out | `claude auth login`, `codex login`, or the Sign in button in the tool market |
| Changes are not in my folder | Expected: they stay on branch `court/<id>` until you seal the decree |
| Seal refuses to merge | Switch back to the branch you issued from; on conflicts the merge is aborted and nothing changes |
| "Stalled Ns" | A CLI was silent too long; raise "Seize when silent" in the rules |
| The Senate is full | The decree waits in the queue and starts by itself |
