<div align="center">

<img width="500" alt="WikiSTAR logo" src="https://github.com/user-attachments/assets/dc331eac-6f8d-4b49-9d94-d0bd14411d79" />

# WikiSTAR User Study

**Instruments and results from the WikiSTAR user study**

[![arXiv](https://img.shields.io/badge/arXiv-2607.12441-b31b1b.svg)](https://arxiv.org/abs/2607.12441)

</div>

This repository holds the materials and results of the user study reported in
[**WikiSTAR: A System for Shedding Light on the Hidden History of Scientific
Wikipedia Articles**](https://arxiv.org/abs/2607.12441) (2026).

It contains everything a reader needs to see what participants were asked and
what they answered: the survey instrument, the session script, and the
per-participant responses.

## Contents

```
.
├── materials/
│   ├── survey.md                 # Likert-scale survey instrument
│   ├── think_aloud_script.md     # session script and prompts
└── results/
    └── responses.csv             # per-participant survey responses
```

## Study design

Three experts took part, each working in a different domain. Each session
combined a think-aloud walkthrough of the system with a survey administered
afterwards.

| | |
|---|---|
| Participants | 3 |
| Format | Think-aloud session followed by a survey |
| Survey scale | 5-point Likert |

The session script in [`materials/`](materials/) lists the tasks participants
worked through and the questions the facilitator asked at each step.

## Survey

The survey covers the interactive views separately, so responses can be read
per view rather than only as a total. See
[`materials/survey.md`](materials/survey.md) for the full wording and item
order.

## Results

Per-participant responses are in
[`results/responses.csv`](results/responses.csv), one row per participant and
one column per survey item. Aggregates and the observations drawn from the
think-aloud sessions are in section 4 in [our paper](https://arxiv.org/abs/2607.12441). 

## Participant privacy

Participants are identified by pseudonym (`P1`, `P2`, `P3`). The repository
contains no names, contact details, or session recordings. 
* `P1` is deeply involved in the Wikipedia community as a writer and editor, and is a PhD candidate in Physics. 
* `P2` is a journalist covering cybersecurity and disinformation, with an MA in the history of science. In their work, they frequently treat Wikipedia's edit record as a lens for examining how knowledge is constructed, contested, and manipulated.
* `P3` is a researcher in the philosophy and history of science, focused on how scientific ideas and models move between fields.


## Citation

```bibtex
@misc{ehrlich2026wikistar,
  title         = {WikiSTAR: A System for Shedding Light on the Hidden History
                   of Scientific Wikipedia Articles},
  author        = {Omer Ehrlich and Nitzan Barzilay and Rona Aviram and Tom Hope},
  year          = {2026},
  eprint        = {2607.12441},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2607.12441}
}
```
