# Template Batch DocGen

A tiny web tool to batch-generate text documents from a template + JSON array.

## Why
People repeatedly ask for “模板批量生成文档/自动化填模板” style tools. This MVP solves it with zero backend and zero login.

## Features
- Placeholder templating with `{{field}}`
- Batch generate from JSON array
- Preview all generated docs
- Download as ZIP (`.txt` files)

## Run locally
Open `index.html` directly, or:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy (Vercel)
Static deployment using `vercel.json`.
