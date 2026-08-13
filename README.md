# morphosort

Do the emergent behaviors in Zhang, Goldstein & Levin's self-sorting
arrays survive losing shared memory?

[*Classical sorting algorithms as a model of morphogenesis*](https://doi.org/10.1177/10597123241269740)
(Adaptive Behavior 33(1), 2025; [arXiv:2401.05375](https://arxiv.org/abs/2401.05375))
reports that arrays of cell-like agents — each running its own local
sorting policy — show unprogrammed competencies: they sort around
damaged cells, temporarily move *against* the sorting gradient to get
past obstacles ("delayed gratification"), and in mixed-algorithm arrays
cluster by algorithm type. The original implementation is one Python
thread per cell, with perception and swaps serialized under a single
global lock: control is decentralized, but knowledge, atomicity, and
reliability are not.

This project reimplements the model as shared-nothing Elixir/BEAM
processes: perception is a belief cache updated by neighbor broadcasts
(push, like biological signaling — and it can be stale), a swap is a
two-phase negotiation that can be refused or fail, cells can be killed
and restarted, and the array can be partitioned. The question,
pre-registered before any of this code existed: which of the paper's
findings survive, under which failure conditions? Either outcome is a
result.

**Status: pre-implementation.** The experiment design, hypotheses, and
conditions matrix were written and frozen before this repo was created;
the write-up series starts with the pre-registration story (link coming
with the first post).

Related work, credited up front: this is not the first actor-model
implementation of the paper —
[micseydel's Scala/Akka version](https://github.com/micseydel/tinker-casting)
exists and negotiates swaps between real actors, though driven by a
central clock. What this project adds is free-running asynchrony (no
global clock or tick), fault injection (message loss, death/restart,
partition, speed heterogeneity), and reproduction of the paper's
metrics over seeded trial distributions.

## Development

```bash
mix deps.get
mix test
```

Property tests (StreamData) guard the swap-protocol invariant — no
value duplicated or lost under any interleaving — before any
experimental result is trusted.

## License

MIT — see [LICENSE](LICENSE). The upstream research code
([Zhangtaining/cell_research](https://github.com/Zhangtaining/cell_research))
has no license file; nothing here is derived from it. The paper is
cited, not copied.
