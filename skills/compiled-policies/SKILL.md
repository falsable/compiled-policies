---
name: compiled-policies
description: >-
  Executable success contracts, parametric policy blocks, and A2-DLC Z3/SMT contract exporter.
  Activate this skill when defining deterministic business policy blocks, validating contracts
  (`contracts/validar.py`), running the 120-task benchmark, or exporting `S*` slice contracts
  to A2-DLC via `bridge_a2dlc.py`.
---

# Compiled Policies Agent Skill (`compiled-policies`)

**compiled-policies** compiles business rules into validated deterministic blocks, reuses them through the cascade identical text → equivalence judge → parameters → generate, and exports a block's invariants as an `S*` slice contract for **A2-DLC** (the SMT check is A2-DLC's; this repo only builds and schema-validates the contract). The benchmark verifiers are frozen (`congelado=True`, $\text{TPR}=1, \text{FPR}=0$).

---

## 1. Core Agent Workflows

### A. Exporting a Policy Block to an A2-DLC `S*` Contract (`bridge_a2dlc.py`)
To generate a `contract.json` (`S*`) for A2-DLC from a compiled block (needs `jsonschema` and the `a2dlc` repo cloned next to this one):

```python
from bridge_a2dlc import exportar_slice_contract, validar_contra_schema_a2dlc
import json

bloque = json.load(open("exp/reutilizacion/bloque_negocio.json", encoding="utf-8"))
contract = exportar_slice_contract(
    bloque,
    slice_id="compras.procesar_solicitudes.v1",
    funcion_nombre="src/compras/politica.py::procesar_solicitudes",
)
ok, msg = validar_contra_schema_a2dlc(contract)
print(ok, msg)
print(json.dumps(contract, indent=2))
```

Or run the bridge tests directly:
```bash
python test_bridge_a2dlc.py     # or: pytest test_bridge_a2dlc.py -q
```

### B. Validating JSON Schema Contracts & Golden Corpus
Before committing changes to contracts or policy blocks:
```bash
python contracts/validar.py
python corpus/grabar.py reproducir   # replay of the golden corpus, no model calls
a2dlc check                          # by hand; no longer a gate in this repo
```

### C. Running the Seeded Benchmark & Perturbation Autotest
```bash
python -m benchmark.generar --por-nivel 10 --extremo 30 --salida benchmark/out
python -m benchmark.verificar benchmark/out
```
*(Guarantees 120/120 valid solutions pass and 360/360 perturbed outputs fail).*
