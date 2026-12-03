# Contributing to Awesome RUA

[Home](README.md) · [Papers](PAPERS.md) · [X posts](POSTS.md)

Suggest a paper, project, post, or correction through [an issue](https://github.com/LambdaHumanoid/Awesome-RUA/issues/new/choose), or fork the repository and open a pull request against `main`.

## Scope

Include work in which a general language or vision-language agent uses a robot through an observation–decision–execution–feedback loop. Both simulation and real hardware are welcome, as are frozen models, supervised adaptation, distillation, and RL. Foundations & Related Work covers robot tool use, executable control, feedback planning, reusable agent skills, and agent-driven robot-policy development. Exclude general VLA policies and broad embodied models included only as comparison baselines or model substrates.

## Add a paper or report

1. Search the existing index by arXiv ID and title. Merge versions of one work into one entry.
2. Add a direct-link title to the appropriate README method section, newest first by initial arXiv submission when known; place undated reports after dated papers. Choose one primary home among Inference-time Agents, Distillation & Imitation, and Reinforcement Learning; mark overlapping stages with short tags. Put benchmarks in Benchmarks & Evaluation. Keep versioned evidence and detailed notes in PAPERS.md.
3. Write a short note describing the model, training signal, action interface, and evaluated environment. Check the methods section before assigning a training label.
4. Identify the evidence: paper, project report, software, or demonstration. Record the version read and actual publication status.
5. Include quantitative results only with their task scope and protocol. Attribute results to the authors. Avoid cross-paper rankings without matched protocols.

```markdown
- **[Full paper title](https://arxiv.org/abs/YYMM.NNNNN)** (YYYY-MM-DD). One-sentence method summary. `Also: RL` [Code](url)

### Short name

**[Full title](primary-source-url)** · Date or Project report.

Authors. Model, training signal, interface, evaluation scope, and limitations.
Sources: [versioned methods](url), [official project](url).
```

Link paper titles to the paper itself and report titles to the original article. Do not route a paper click through a local note anchor. Distillation means weight transfer here; external playbooks with frozen weights belong under inference-time methods.

For abstract-only screening, label the entry as a candidate or adjacent work. Do not present unexamined mechanisms as reviewed. Do not infer a public code/model release from a “coming soon” button, or infer “first” from the earliest item in this list.

## Add an X post

Use a canonical original-post URL, author, date, a one-sentence paraphrase, and the associated primary source. Prefer authors and research organizations. Identify opinion, proposed future work, and third-party summaries explicitly. Record whether only a search excerpt was read. Never commit account cookies, browser exports, private messages, or authentication data.

## Before submitting

- Open new source links and check that they support the entry.
- Verify relative links and section anchors; preview Markdown tables.
- Label project reports explicitly within their method category, and distinguish simulation from real-robot evidence.
- Update the reviewed date only for material actually checked.

Periodic additions can be made through ordinary commits or pull requests. No scheduled collection or background posting is configured by this repository.

## Attention evidence for related work

Use relevance to RUA as the inclusion gate, then record available academic and community attention. Cite the exact OpenAlex record and count, HF paper page and displayed upvotes, or original X announcement and views. Always include the retrieval date. Keep these metrics separate; do not sum citations across duplicate versions or combine social views with citations into a ranking. Missing values are unknown, not zero. Preserve discrepancies between paper pages and cached listings in ATTENTION.md, and update the structured snapshot with the same values. Recent reports may be included before citations accumulate when their source and relevance are clear.

Keep catalog prose direct: describe each work’s method and contribution. Put training stages in the entry; omit defensive taxonomy explanations and generic classification disclaimers.
