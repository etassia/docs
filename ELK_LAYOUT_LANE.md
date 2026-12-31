# ELK layout lane decision

Grid placement remains the default for every diagram type; ELK placement is
opt-in through `layout_engine: :elk` (and Mermaid frontmatter
`config.layout: elk` where supported). This keeps existing goldens byte-stable
within the current version triple (`document 0.1`, `layout_engine elkr 0.2.0
layered`, `renderer etassia`).

A future ELK-default lane must enter as a new versioned layout engine entry in
the version triple and pass the layout-parity measurements against the
re-pinned Mermaid oracle before any default change. Changing the default
without a new triple would silently alter bytes and is prohibited.
