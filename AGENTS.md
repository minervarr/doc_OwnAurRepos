# doc-aur-packages: documentation repository

SPLIT LAYOUT. The original repository (ownAurRepos) contained only two AUR package recipes (PKGBUILD + .SRCINFO + .gitignore each)
and a tracked copy of the git_wrapper binary. It had NO documentation. Old path -> new location:

- badged-bin/, shader-slang-git-nerio-original/ -> src-aur-packages/ (same relative paths; the recipes are the packaging itself)
- NOT carried over: the binary git_wrapper (it must not be versioned).
- no README/manual existed: nothing was invented; this file is the only content of this repository.
- test-aur-packages/ -> NEW checks (the original had none): bash -n of each PKGBUILD and .SRCINFO == 'makepkg --printsrcinfo'.

Notes: badged-bin packages the upstream project jfernandez/badged (license MIT upstream). shader-slang-git-nerio-original is a
copy of a third-party AUR recipe (its header names another maintainer); 'nerio-original' in the name is the author's marker.

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
