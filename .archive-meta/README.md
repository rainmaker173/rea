# Upstream backup
This private repository maintains a browsable source snapshot on main. The .github and .archive-meta directories are reserved for local archival controls.
Full upstream Git branch/tag history, including the original workflows, is in each verified Releases bundle. No upstream code is run.
To restore a downloaded bundle: run `git clone --mirror upstream.bundle restored.git`. Compare refs with refs.tsv and verify checksums using SHA256SUMS.
No LFS objects, external submodule repositories, upstream release assets, issues or PR discussions are included.
