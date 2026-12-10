# Documents and notebook

This repository contains a technical report PDF and a Jupyter notebook:

- [`ArnonSantos_DNC_Technical_Report.pdf`](ArnonSantos_DNC_Technical_Report.pdf)
- [`assistable.ipynb`](assistable.ipynb)

The authorship and redistribution terms for all included material have not
been established in this review. No repository-wide license is asserted. The
notebook's dependencies, inputs, and recorded outputs have not been validated;
do not treat it as a verified reproduction recipe.

## Offline structure check

The following checks only that the notebook is well-formed JSON. It does not
execute the notebook or verify its scientific or technical results.

```bash
python3 -m json.tool assistable.ipynb > /dev/null
```
