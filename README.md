# LeanMachineLearning bridges

The dataset by which evidence stores carry reviews of LeanMachineLearning, Statlib and LMLExplore
across an update of Mathlib.

When Mathlib rewrites a definition, every declaration resting on it changes meaning hash, though it
reads the same: after the update from Mathlib fc4f59e to 31ce06e, nearly all of LeanMachineLearning
did, through the order on `ℝ≥0∞` and all of measure theory above it. A review of such a declaration
reads as stale. [mathlib-bridges](https://github.com/LeanTrustBuilders/mathlib-bridges) proves the old
and the new versions of the rewritten definitions equal (bridges). This repository puts those bridges
and the library in one environment, and its dataset gives each declaration resting on a bridged
definition its meaning hash with the bridged definitions keeping their old hashes (the facet
`bridge.restored`, by `trust-extract --restored`). When that is a review's hash, the declaration
reads the same as the version reviewed and differs only where bridges prove the two versions equal:
the review is carried to the current version (S3's carry, `defeq` when all those bridges are
definitional, `eq` otherwise).

## What is here

```
lakefile.toml    LMLExplore (with LeanMachineLearning and Statlib) and mathlib-bridges, pinned
LMLBridges.lean  imports mathlib-bridges, so that its bridges are in the environment
```

There are no proofs here: the bridges are mathlib-bridges'. A declaration whose restored hash is not
its review's rests on something else that changed: a definition no bridge proves yet (an open goal of
mathlib-bridges), or one LeanMachineLearning rewrote itself.

## Workflows

* **Build**: builds everything, extracts the dataset of LMLExplore, LeanMachineLearning and Statlib
  with `--restored`, and on `main` publishes it as the release `dataset-<commit12>`. Mathlib comes
  from its cache, Tau Ceti from its public Lake cache, and the rest from Lake's artifact cache kept
  between runs (`actions/cache`): only what changed since is compiled.
* **Follow**: daily, moves the pins to LMLExplore's and mathlib-bridges' latest commits when both are
  on one Mathlib, and merges the change once it builds: as a pull request of the bridges bot when
  there is one (a GitHub App: secrets `BRIDGES_APP_ID` and `BRIDGES_APP_KEY`, variable
  `BRIDGES_BOT`), else with the workflow's own token.

The stores LeanMachineLearning/LML-evidence and LMLExplore-evidence list this repository in their
`store.json` (`bridges`); their carries workflow cites its latest dataset.
