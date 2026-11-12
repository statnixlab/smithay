# NVIDIA desktop Smithay dependency

This branch is `machine/nvidia-desktop` for the RTX 4070 SUPER machine `cachyos`.
It is the Smithay revision pinned by official niri plus one patch: the
previous-framebuffer retention change from Smithay PR #2151 (upstream commit
`0c649d2d6824b60b7bfe27f1fdb5f2fbf4311ac4`). The current upstream base is
`54cf9c10fe214066f2e69f43784aafde0d921682`. The preceding machine branch
is archived at `archive/nvidia-desktop-20261126`.

When official niri moves to a newer Smithay revision, create a branch from that
revision, `git cherry-pick -x` the retention patch, then update the Niri pin.

`origin` is `https://github.com/statnixlab/smithay.git`; `upstream` is
`https://github.com/Smithay/smithay.git`. Rebuild the branch on a review branch
and tag the previous state before replacing it. The Niri machine branch pins the
integrated commit in Cargo.toml and Cargo.lock. Update both pins and the matching
desktop-config source lock after an approved source update.

This workaround belongs to the NVIDIA desktop. Do not apply it to the AMD
laptop or merge whole machine branches. Verify actual host, hardware, branch,
remotes and dirty state before changing or pushing. Preserve unrelated work.
Do not rebuild, install or restart the compositor merely to save source history.
The imported patch retains one trailing space in an existing comment so its
source content remains identical to the verified desktop build input.
