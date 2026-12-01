# Deltakit-Stim wheel check

This independent smoke test imports the installed binding, samples a deterministic circuit, and checks its detector error model. The linked video shows the actual command and output on Apple silicon macOS for CPython 3.11 through 3.15, with captions describing a proposed release-testing workflow. The captions and test were prepared with AI assistance.

- [Upstream scope discussion](https://github.com/Deltakit/deltakit-stim/issues/52)
- [Captioned test demo](../../releases/tag/community-fund-demo)

To run the check in a clean Python environment:

```sh
python -m pip install 'deltakit-stim==0.2.7'
python check-wheel.py
```
