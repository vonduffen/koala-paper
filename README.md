# Koala — paper

**Cross-Substrate Tactical Representations and Zero-Shot Transfer in Graph-Based Go**

Working draft (v3). The research write-up for the [Koala](https://github.com/vonduffen/koala)
graph-Go engine.

- 📄 **Read it:** [`koala_draft.md`](koala_draft.md) (renders on GitHub) · [`koala.pdf`](koala.pdf) (typeset)
- 🦘 **Engine + playable webapp:** https://github.com/vonduffen/koala · https://vonduffen.github.io/koala/

## What it's about

A coordinate-free, topology-aware graph neural network + MCTS plays Go on arbitrary Euclidean
tilings — and a verified non-planar diamond-cubic 3-D lattice — with a single weight set. The paper:

1. characterizes that one engine across heterogeneous substrates (square, hexagonal, triangular,
   snub-square, Penrose, and the 3-D diamond-cubic lattice);
2. runs a **feature-leakage-controlled** probing analysis showing cross-substrate tactical
   *decodability* is largely architectural rather than a learned substrate-invariant abstraction; and
3. reports a matched-budget, **multi-seed** behavioral transfer study (the mixture agent beats a
   square specialist zero-shot on unseen aperiodic and 3-D boards).

Claims are deliberately bounded; a few `[TODO]` follow-ups remain noted in the text.

## Rebuild the PDF

```sh
pandoc koala_draft.md -o koala.pdf --pdf-engine=weasyprint --css=paper.css
```
