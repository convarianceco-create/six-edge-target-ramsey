# The Bowtie Is the Unique Six-Edge Counterexample for Target Ramsey Numbers

We prove that $\operatorname{TR}(G)=R(G)$ for every isolate-free simple graph $G$ with six edges and more than five vertices. Together with Yoshida's result for graphs on at most five vertices, this leaves the bowtie as the unique isolate-free six-edge graph with $\operatorname{TR}(G)>R(G)$, up to isomorphism. [Yoshida's preprint](https://arxiv.org/abs/2612.02508)

The [v1.0.0 release](https://github.com/convarianceco-create/six-edge-target-ramsey/releases/tag/v1.0.0) contains the English manuscript and reproduction archive. The proof combines graph-theoretic arguments and exact finite checks over 62 target graphs.

## Reproduce the proof checks

Extract `six-edge-target-ramsey-reproduction.zip` and run the following commands from the directory containing `local.py`. Use Python 3.10 or later with assertions enabled.

```sh
python -B local.py
python -B extremal.py
python -B crosscheck.py
```

The first two programs check the finite assertions used in the proof. The third independently reproduces the small-host classification and verifies all 32,768 extensions in the four exceptional groups. The corresponding `.txt` files record the expected results.

For the target consisting of two disjoint triangles, Lean 4.35.0 verifies the nine-vertex local lemma. This verifies coverage of the eight-vertex colouring representatives, 42 exceptional classes, and 10,752 extensions. Run `./verify.ps1` from `lean` in PowerShell. The finite checks use `native_decide`. See `lean/README.md` and `lean/verification.txt` in the archive for details and the axiom report.

## Contribution disclosure

OpenAI Codex models contributed to proof search, computational verification, Lean formalisation, and manuscript preparation.


