# Verify an assembly

In a recursive checkout use a fresh Python 3.12 virtual environment and
Node.js 22. Run these commands from the assembly root.

```sh
python -B scripts/validate-foundry.py
python -m pip install --only-binary=:all: --require-hashes -r components/openXfoundry/code/requirements.txt
python -I -B code/run.py --engine independent --scenario duplicate
python -I -B code/run.py --engine foundry --scenario R12/transfer
python -I -B code/run.py --engine foundry --scenario R11/recheck
```

The first two results must match with one execution each. The revoked
delivery must have zero executions and no result. Verify a stale or absent
mount fails even if another copy is installed. The independent command
requires only the code leg and Python.
