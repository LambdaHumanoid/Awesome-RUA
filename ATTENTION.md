# Attention evidence — 2026-12-03

[Home](README.md) · [Research notes](PAPERS.md)

This snapshot supports selection for Foundations & Related Work. It is a selective reading list, not an exhaustive citation ranking or a claim that every included paper is currently trending.

## How to interpret the numbers

- **Citations:** OpenAlex `cited_by_count` for one title-matched record, fetched from its public API. Conference and preprint records may be merged or separate; counts were not summed across versions. The linked record identifies exactly what was counted. Semantic Scholar returned HTTP 429, so counts come from OpenAlex consistently.
- **HF:** the visible `Upvote` count on the paper page accessed on 2026-12-03. This is the displayed cumulative count, not votes earned that day, daily rank, or GitHub stars. Retrieval can reflect a cached page. A displayed dash is recorded as unavailable, not zero.
- **X:** the original post's view count read from the browser accessibility state on 2026-12-03, Asia/Shanghai. This is post-level reach, not unique readers, paper citations, or a sum over a thread. Only the two posts actually inspected have counts.
- **Missing:** `—` means not verified in this pass. It never means zero. Recent papers can be included for a verified community signal or a clear methodological connection even before citations accumulate.

Selection first requires a clear RUA connection. Historical anchors use citation evidence; recent additions use available HF or original-post attention together with primary-source relevance. We do not impose one cross-year popularity threshold or combine these incomparable metrics into a ranking.

## Source-linked snapshot

| Work | OpenAlex citations | HF upvotes | Original X post views |
| --- | --- | --- | --- |
| [Cléo: From Robot-Use To Robot-Dev Agents](https://cleo.blog/) | — | — | [84,267](https://x.com/junyi42/status/2127845681163599947) |
| [RoMA](https://arxiv.org/abs/2611.41797) | — | [9](https://huggingface.co/papers/2611.41797) | — |
| [PEAR / Robot-Use RL](https://arxiv.org/abs/2611.18562) | — | [—](https://huggingface.co/papers/2611.18562) | [121,321](https://x.com/jmtang42/status/2121303649976455502) |
| [Gym-Anything for Robotics: Scaling physical simulations with digital agents](https://arxiv.org/abs/2610.40565) | — | [—](https://huggingface.co/papers/2610.40565) | — |
| [HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World](https://arxiv.org/abs/2610.23479v3) | — | [54](https://huggingface.co/papers/2610.23479) | — |
| [ASPIRE: Agentic /Skills Discovery for Robotics](https://arxiv.org/abs/2607.00272) | — | [23](https://huggingface.co/papers/2607.00272) | — |
| [ENPIRE: Agentic Robot Policy Self-Improvement in the Real World](https://arxiv.org/abs/2606.19980) | — | [14](https://huggingface.co/papers/2606.19980) | — |
| [Playful Agentic Robot Learning (RATs)](https://arxiv.org/abs/2606.19419) | — | [48](https://huggingface.co/papers/2606.19419) | — |
| [RHO: Your Coding Agent is Secretly a Roboticist](https://arxiv.org/abs/2606.16458) | — | [—](https://huggingface.co/papers/2606.16458) | — |
| [RoboBrain 2.0 Technical Report](https://arxiv.org/abs/2507.02029) | — | [36](https://huggingface.co/papers/2507.02029) | — |
| [π0.5](https://arxiv.org/abs/2504.16054) | [2,625](https://openalex.org/W4414674749) | [5](https://huggingface.co/papers/2504.16054) | — |
| [Gemini Robotics](https://arxiv.org/abs/2503.20020) | [778](https://openalex.org/W4409015946) | [31](https://huggingface.co/papers/2503.20020) | — |
| [Magma](https://arxiv.org/abs/2502.13130) | [274](https://openalex.org/W4413147337) | [58](https://huggingface.co/papers/2502.13130) | — |
| [ReKep](https://arxiv.org/abs/2409.01652) | [578](https://openalex.org/W4402955063) | [—](https://huggingface.co/papers/2409.01652) | — |
| [OpenVLA](https://arxiv.org/abs/2406.09246) | [5,406](https://openalex.org/W4399695759) | [46](https://huggingface.co/papers/2406.09246) | — |
| [Eureka](https://arxiv.org/abs/2310.12931) | [1,111](https://openalex.org/W4387839203) | [26](https://huggingface.co/papers/2310.12931) | — |
| [RT-2](https://arxiv.org/abs/2307.15818) | [4,149](https://openalex.org/W4385473486) | [34](https://huggingface.co/papers/2307.15818) | — |
| [VoxPoser](https://arxiv.org/abs/2307.05973) | [1,439](https://openalex.org/W4384264726) | [4](https://huggingface.co/papers/2307.05973) | — |
| [Voyager](https://arxiv.org/abs/2305.16291) | [4,424](https://openalex.org/W4378505261) | [13](https://huggingface.co/papers/2305.16291) | — |
| [PaLM-E](https://arxiv.org/abs/2303.03378) | [4,461](https://openalex.org/W4323572061) | [—](https://huggingface.co/papers/2303.03378) | — |
| [Code as Policies](https://arxiv.org/abs/2209.07753) | [2,733](https://openalex.org/W4383097638) | [1](https://huggingface.co/papers/2209.07753) | — |
| [Inner Monologue](https://arxiv.org/abs/2207.05608) | [1,983](https://openalex.org/W4285428875) | [—](https://huggingface.co/papers/2207.05608) | — |
| [SayCan: Do As I Can, Not As I Say](https://arxiv.org/abs/2204.01691) | [4,155](https://openalex.org/W4224912544) | [1](https://huggingface.co/papers/2204.01691) | — |

## Citation matching and reuse

The [structured snapshot](data/attention-2026-12-03.json) preserves the paper identifier, linked record title/DOI, metric values, and retrieval date. OpenAlex record publication years can reflect conference publication; README years follow the initial paper release instead. The source API for an OpenAlex identifier is `https://api.openalex.org/works/{W-id}`.

For X, Cléo's original announcement was posted on 2026-12-02 and PEAR's on 2026-11-14 in the displayed Asia/Shanghai timezone. Their original-post counts were 84,267 and 121,321 respectively. Views for other work were not inferred from reposts, search snippets, likes, or videos.

## Version and metric checks

- HexaShell: the directly opened HF paper page displayed **54**, while an HF search listing displayed 61. We retain the directly observed paper-page value. HF still shows an older title and abstract; method descriptions use [arXiv v3](https://arxiv.org/abs/2610.23479v3), revised 2026-11-03.
- RATs: the directly opened HF paper page displayed **48**, matching the weekly listing. A different indexed listing showed 50. We retain 48 as the observed snapshot, not an asserted globally synchronized live count.
- ASPIRE: the opened HF paper page displayed **23**; an indexed snippet showed 27. We retain the opened page value.
- ENPIRE: the author's [project](https://enpire-research.github.io/) labels its showcased 99% result **pass@8**. It is not ordinary single-attempt success; no such performance ranking is used here.
- Gym-Anything and RHO are included for methodological continuity; this pass does not establish high numeric attention for them. Cléo is a [project report](https://cleo.blog/), not a verified arXiv paper.
