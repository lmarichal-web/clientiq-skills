# ClientIQ Design Skills

Base de datos de diseño con 2,900+ patterns searchables.
Incluye: UI styles, colores, fonts, animaciones, microcopy, y más.

## Qué hay adentro

- `data/` — 16 archivos CSV con todos los patterns
- `scripts/` — search engine (Python 3, sin dependencias)

## Cómo se usa

```bash
cd scripts
python3 search.py "card hover glow" --domain motion -n 3
python3 search.py "error validation form" --domain microcopy -n 3
python3 search.py "fintech dashboard" --domain style -n 3
python3 search.py "SaaS clean modern" --domain typography -n 3
```
