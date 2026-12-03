---
name: objaverse-assets
description: Search Objaverse annotations and download Creative Commons GLB objects.
license: MIT
compatibility: "dcc-mcp-core 0.18+, required Python package: objaverse"
metadata:
  dcc-mcp:
    version: v0.1.0
    dcc: python
    layer: domain
    tags:
      - asset
      - objaverse
      - huggingface
      - creative-commons
      - glb
      - download
    search-hint: "objaverse, creative commons 3d dataset, hugging face 3d objects, glb download"
    tools: tools.yaml
    runtimes: runtimes.yaml
---

# Objaverse Assets

All three tools require the `objaverse` Python package in the target adapter
Python environment. Install it separately; this skill does not install packages.

Use this skill to sample Objaverse UIDs, inspect annotations, and download GLB
objects. Fetch object annotations separately and preserve the per-object license
and attribution with downloaded files; the download result contains only a
general license notice. Downloads can replace existing files with the same name.
