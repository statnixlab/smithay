# NVIDIA desktop Smithay dependency

This branch is `machine/nvidia-desktop` for the RTX 4070 SUPER machine `cachyos`.
It preserves the deployed previous-framebuffer retention patch from Smithay
PR #2151, applied to base `79bbed5e1199090d787115614847a79c76607181`.
The patch is attributed to upstream commit
`0c649d2d6824b60b7bfe27f1fdb5f2fbf4311ac4`.

`origin` is `https://github.com/statnixlab/smithay.git`; `upstream` is
`https://github.com/Smithay/smithay.git`. Preserve the complete ancestry and
review upstream updates on a separate branch. The Niri machine branch pins the
integrated commit in Cargo.toml and Cargo.lock. Update both pins and the matching
desktop-config source lock after an approved source update.

This workaround belongs to the NVIDIA desktop. Do not apply it to the AMD
laptop or merge whole machine branches. Verify actual host, hardware, branch,
remotes and dirty state before changing or pushing. Preserve unrelated work.
Do not rebuild, install or restart the compositor merely to save source history.
The imported patch retains one trailing space in an existing comment so its
source content remains identical to the verified desktop build input.
