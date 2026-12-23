## Tool versioning

This repo is a tool: it holds no experiments and no results, except comparison units (`sims/<slug>/`, `datasets/<slug>/`) that preregister predictions comparing the tool's output with other tools, as an extension of the test suite (TOOL_VERSIONING.md §1a), including bench sims (`kind = "bench"`, §1b) that check the tool against reference implementations in other repos, pinned by tag, within tolerances the owner fixed before scoring. Follow `.agents/protocols/TOOL_VERSIONING.md` before changing anything that alters the tool's output, its version or its releases:

- One version, in one source, mirrored in `CITATION.cff` (and `TOOL.toml`); releases are annotated `vX.Y.Z` tags, never moved.
- A release that changes an output bumps MINOR and lists it under `### Outputs changed` in the release notes (the `vX.Y.Z` tag message, published as the host's release), naming the consumers to re-run. A PATCH never changes an output.
- Before changing anything a consumer uses, look it up in the consumers list (a public tool keeps none: §4). When tagging a new version, run every bench sim at it, then run `python3 .agents/tools/release-check` before tagging.
