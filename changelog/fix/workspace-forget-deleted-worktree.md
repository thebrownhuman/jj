`jj workspace forget` in a colocated repo now removes Git's record of the
workspace's worktree even if the workspace directory was already deleted, so
`jj workspace add` can use the same path again.
[#10953](https://github.com/jj-vcs/jj/issues/10953)
