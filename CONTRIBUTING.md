# Contributing to Awesome RUA

[Home](README.md) · [Papers](PAPERS.md) · [X posts](POSTS.md)

Suggest a paper, project, post, or correction through [an issue](https://github.com/LambdaHumanoid/Awesome-RUA/issues/new/choose), or fork the repository and open a pull request against `main`.

## Scope

Include work in which a general language or vision-language agent uses a robot through an observation–decision–execution–feedback loop. Both simulation and real hardware are welcome, as are frozen models, supervised adaptation, distillation, and RL. Foundations and robot-policy development belong in their labeled sections. A generic VLA, navigation, or robotics paper needs a concrete connection to robot-use agents.

## Add a paper or report

1. Search the existing index by arXiv ID and title. Merge versions of one work into one entry.
2. Add the paper to the relevant table, newest first by initial public release. Link a versioned paper and available official resources.
3. Write a short note describing the model, training signal, action interface, and evaluated environment. Check the methods section before assigning a training label.
4. Identify the evidence: paper, project report, software, or demonstration. Record the version read and actual publication status.
5. Include quantitative results only with their task scope and protocol. Attribute results to the authors. Avoid cross-paper rankings without matched protocols.

```markdown
| YYYY-MM-DD | [Work](#work) | Model; adaptation | Interface; evaluation | [Paper vN](url) · [Code](url) |

### Work

**Full title.** Authors. Mechanism and scope. Evidence and material limitations.
Sources: [versioned methods](url), [official project](url).
```

For abstract-only screening, label the entry as a candidate or adjacent work. Do not present unexamined mechanisms as reviewed. Do not infer a public code/model release from a “coming soon” button, or infer “first” from the earliest item in this list.

## Add an X post

Use a canonical original-post URL, author, date, a one-sentence paraphrase, and the associated primary source. Prefer authors and research organizations. Identify opinion, proposed future work, and third-party summaries explicitly. Record whether only a search excerpt was read. Never commit account cookies, browser exports, private messages, or authentication data.

## Before submitting

- Open new source links and check that they support the entry.
- Verify relative links and section anchors; preview Markdown tables.
- Keep project reports separate from formal papers and simulation separate from real-robot evidence.
- Update the reviewed date only for material actually checked.

Periodic additions can be made through ordinary commits or pull requests. No scheduled collection or background posting is configured by this repository.
