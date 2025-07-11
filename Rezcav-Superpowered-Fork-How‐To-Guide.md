# Syncing Fork with Upstream Repository

This guide explains how to pull the latest changes from the original Superpowered repository into our forked repository.

## Initial Setup (One-time only)

When you first clone our fork, you need to configure the upstream remote:

```bash
git remote add upstream https://github.com/superpoweredSDK/Low-Latency-Android-iOS-Linux-Windows-tvOS-macOS-Interactive-Audio-Platform.git
```

Verify the remote was added:
```bash
git remote -v
```

You should see:
- `origin` - points to our fork
- `upstream` - points to the original Superpowered repository

## Syncing Process

To pull in the latest Superpowered changes:

1. **Update your local main branch**
   ```bash
   git checkout main
   git pull
   ```

2. **Fetch the latest upstream changes**
   ```bash
   git fetch upstream
   ```

3. **Create a new branch for the merge**
   ```bash
   git checkout -b your-name/merge-new-superpowered
   ```

4. **Merge the upstream changes**
   ```bash
   git merge upstream/master
   ```

5. **Resolve conflicts** (if any)
   - Git will indicate which files have conflicts
   - Edit the conflicted files to resolve issues
   - Stage the resolved files: `git add .`
   - Complete the merge: `git commit`

6. **Test thoroughly** before pushing

7. **Push and create a pull request**
   ```bash
   git push origin your-name/merge-new-superpowered
   ```

## Notes

- The upstream remote only needs to be added once per local clone
- The original Superpowered repository uses `master` as its default branch, while we use `main`
- Always create a new branch for merging upstream changes rather than merging directly into `main`
- Consider scheduling regular upstream syncs to avoid large, complex merges

## Troubleshooting

**Error: "fatal: 'upstream' does not appear to be a git repository"**
- Solution: Add the upstream remote using the command in the Initial Setup section

**Large number of conflicts**
- This usually happens when too much time has passed between syncs
- Consider breaking the merge into smaller chunks or syncing more frequently