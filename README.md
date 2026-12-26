# The Generative Horizon

**“Migration completed.” Would you put that in the release notes?**
In a classroom example, one record covers four of twelve components.
Another has a verified receipt covering all twelve. A summary that keeps
only the sentence makes those two records indistinguishable.

[Read the paper](https://hermes-labs.ai/research/the-generative-horizon) · [PDF](generative-horizon-applied-hermeneutics-ai-self-report.pdf) · [Publication index and summaries](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/generative-horizon)

## Follow a claim into memory

[Open in Colab](https://colab.research.google.com/github/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/horizon.ipynb) and choose **Runtime → Run all**, or [read the Python notebook on GitHub](https://github.com/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/horizon.ipynb).
The notebook adapts [Figure 1](https://hermes-labs.ai/research/the-generative-horizon#fig-recursive-conditioning)
into a hand-written example. Predict which details survive each step.

| Record | Original fields retained | What the reader can see |
| --- | ---: | --- |
| Initial report | 5/5 | The claim, its basis, a partial repository scan, and the labels “unverified” and “provisional” |
| Summary | 3/5 | The claim, its basis and “unverified” |
| Memory | 1/5 | “Migration completed.” |

Restore just `verification`. The count rises to 2/5. Would you sign off?
Now change only the correction’s claim to “Migration completed in
production.” The checks still pass even though the log covers staging only.
The exercise measures exact field retention in constructed records. It
cannot tell you how a model would behave or whether a migration succeeded.

## Use it in class or in a code review

- **Teach a 15-minute lesson.** [Same Words, Different Evidence](https://hermes-labs.ai/research/the-generative-horizon/lesson)
  asks students to compare the two records above and rewrite the handoff.
  [Download the worksheet and instructor guide (PDF)](https://hermes-labs.ai/research/the-generative-horizon/worksheet.pdf).
- **Inspect a real compressor.** With [Langstate](https://hermes-labs.ai/langstate) installed,
  run `langstate demo` and inspect which named strings survived compression.
  Which check would catch a claim whose wording survived but whose
  verification status disappeared? A literal match alone cannot settle that question.

## The argument

For a language-model agent, instructions, prior turns, tool results and
corrections shape what it can generate next. The paper calls this situation
the **generative horizon**. A retained output can become evidence, policy
or permission in a later step. The paper calls that process
[recursive interpretive conditioning](https://hermes-labs.ai/research/the-generative-horizon#sec-2-2).

A model’s account of its own reasoning can also influence subsequent
reasoning. [Section 5.2](https://hermes-labs.ai/research/the-generative-horizon#sec-5-2) asks how to separate
measurement from intervention. This conceptual preprint makes no claim
of an inner observer, privileged access or phenomenal awareness.

## Read and cite

> Rolando Bosch, “The Generative Horizon: Applied Hermeneutics, Linguistic
> Attractors, and the Limits of Model Self-Report,” Zenodo
> preprint (2026). <https://doi.org/10.5281/zenodo.21659634>

All versions · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21659633.svg)](https://doi.org/10.5281/zenodo.21659633)

[Hosted PDF](https://hermes-labs.ai/papers/generative-horizon-applied-hermeneutics-ai-self-report.pdf) · [PhilArchive](https://philarchive.org/rec/BOSTGH)

The [Author’s Note](https://hermes-labs.ai/research/the-generative-horizon#authors-note)
traces the inquiry before AI-assisted composition and explains how Bosch
directed AI systems to generate and extensively revise the prose. Bosch takes
responsibility for the argument and its errors. Hermes Labs used AI to draft
the classroom lesson and worksheet.

## Files

- [Paper PDF](generative-horizon-applied-hermeneutics-ai-self-report.pdf) · [Markdown manuscript](generative-horizon-applied-hermeneutics-ai-self-report.md) · [LaTeX source](generative-horizon-applied-hermeneutics-ai-self-report.tex)
- [BibTeX](CITATION.bib) · [Citation File Format](CITATION.cff)
- [Schema.org](metadata.json) · [CodeMeta](codemeta.json) · [Zenodo metadata](.zenodo.json) · [Retrieval guide](llms.txt)
- [CC BY 4.0 terms](LICENSE.md) · [Checksums](SHA256SUMS)

From the repository root, run `shasum -a 256 -c SHA256SUMS` to verify the
files listed for this revision.

## Related work

The companion empirical preprint examines what operational records can
establish about agent behavior.

> Rolando Bosch, “Precise Records, Unstable Meanings: Measurement Validity and
> Unsupported Claims Derived from AI Agent Telemetry,” Zenodo
> preprint (2026). <https://doi.org/10.5281/zenodo.21652317>

The papers address distinct evidentiary questions. Neither validates the other.
