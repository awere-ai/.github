<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/awere-ai/awere/main/docs/_theme/brand/awere-horizontal-reverse.svg">
    <img src="https://raw.githubusercontent.com/awere-ai/awere/main/docs/_theme/brand/awere-horizontal-color.svg" width="40%" alt="AWERE">
  </picture>

  <p><strong>Agent World Experiment &amp; Reproducibility Engine</strong></p>
</div>

AWERE is a framework for reproducible experiments with AI agents. It runs on your own machine.
Go back to any saved point of a run, change one decision and see what happens next.

- **Reproducible.** With repeatable code, the same inputs and recorded model replies, you can get the same result again.
- **Sandboxed.** Choose a sandbox to keep agents away from your files and the open network.
- **Verifiable.** Share a run in one file. A separate program checks the record without running your code.

```bash
python -m pip install awere awere-sdk awere-verify
```

- Documentation and tutorial: [awere.dev](https://awere.dev/)
- Code and specification: [awere-ai/awere](https://github.com/awere-ai/awere), under the Apache-2.0 licence
- Packages on PyPI: [awere](https://pypi.org/project/awere/), [awere-sdk](https://pypi.org/project/awere-sdk/) and the independent verifier [awere-verify](https://pypi.org/project/awere-verify/)
