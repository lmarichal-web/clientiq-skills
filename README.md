# ClientIQ Design & Automation Skills

Base de datos con 3,000+ patterns searchables para diseño UI/UX y automatización.

## Qué hay adentro

- `data/` — 17 archivos CSV con todos los patterns
- `scripts/` — search engine BM25 (Python 3, sin dependencias)

## Cómo se usa

```bash
cd scripts
python3 search.py "<query>" --domain <domain> -n 3
```

## Domains disponibles (14)

| Domain | Patterns | Qué busca |
|--------|----------|-----------|
| style | 85 | UI styles + AI prompts + CSS keywords |
| color | 161 | Color palettes por producto |
| typography | 74 | Font pairings + Google Fonts imports |
| google-fonts | 1924 | Full Google Fonts catalog |
| product | 162 | Product → style recommendations |
| landing | 35 | Landing page patterns |
| chart | 26 | Chart types + libraries |
| ux | 99 | UX guidelines Do/Don't |
| icons | 105 | Icon recommendations |
| react | 45 | React performance patterns |
| web | 30 | Web app interface guidelines |
| **motion** | **100** | **Animation patterns (Framer Motion + CSS + Tailwind)** |
| **microcopy** | **70** | **UX writing patterns (español incluido)** |
| **n8n** | **28** | **n8n workflow recipes (Supabase + Resend + Claude + ElevenLabs)** |
