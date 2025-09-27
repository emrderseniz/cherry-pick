# 🍒 Cherry Pick on Comment

GitHub Actions workflow that automatically creates cherry-pick PRs when a comment `/cherry-pick <branch>` is posted on any Pull Request.

## ✨ Features

- **Smart Commit Analysis**: Automatically identifies which commits will have conflicts
- **Dual PR Creation**: 
  - Clean commits → Ready-to-merge PR
  - Conflicted commits → Draft PR for manual resolution
- **Real-time Feedback**: Emoji reactions and detailed comments
- **Merge Commit Handling**: Properly handles merge commits
- **Turkish & English Support**: Bilingual status messages

## 🚀 Quick Start

### 1. Add to Your Repository

Create `.github/workflows/cherry-pick-on-comment.yml` in your repository:

```yaml
# Copy the entire workflow from cherry-pick-on-comment.yml
```

### 2. Set Permissions

The workflow requires these permissions (already configured):
- `contents: write` - To create branches and commits
- `pull-requests: write` - To create PRs and comments

### 3. Usage

Comment on any Pull Request with:
```
/cherry-pick target-branch-name
```

**Examples:**
- `/cherry-pick main`
- `/cherry-pick release/v2.0`
- `/cherry-pick hotfix-branch`

## 📋 How It Works

### Step-by-Step Process

1. **Trigger Detection**: Activated when `/cherry-pick <branch>` comment is posted on a PR
2. **Commit Analysis**: Tests each commit to identify conflicts before processing
3. **Branch Validation**: Ensures target branch exists
4. **Smart Processing**:
   - ✅ **Clean commits** → Immediate cherry-pick to ready-to-merge PR
   - ⚠️ **Conflicted commits** → Cherry-pick with conflict markers to draft PR
5. **Results Summary**: Detailed comment with links to created PRs

### What You Get

#### For Clean Commits:
- 🚀 **Ready-to-merge PR** with clean cherry-picked commits
- Automatic conflict-free processing
- No manual intervention needed

#### For Conflicted Commits:
- 🔧 **Draft PR** with conflict markers
- Clear identification of problematic commits
- Manual resolution workflow

## 🎯 Use Cases

### Perfect For:
- **Hotfix deployment**: Quick cherry-pick to release branches
- **Feature backporting**: Moving features to maintenance branches  
- **Multi-version support**: Maintaining multiple release versions
- **Team collaboration**: Easy cherry-picking without command line

### Example Scenarios:

**Scenario 1: Hotfix**
```
PR #123 contains bug fix → Comment "/cherry-pick release/v1.2"
→ Creates hotfix PR ready for immediate deployment
```

**Scenario 2: Feature Backport**
```
PR #456 adds new feature → Comment "/cherry-pick support/v2.x"
→ Creates backport PR (may need conflict resolution)
```

## 📊 Output Examples

### Successful Cherry-pick
```
🍒 Cherry-pick completed!

📊 Summary: 3 commits processed (to release/v1.2 branch)

✅ Clean Commits: 2 commits - PR #789
   └─ 🚀 Ready to merge!

⚠️ Conflicted Commits: 1 commit - PR #790  
   └─ 🔧 Manual resolution required (Draft PR)
```

### Error Handling
```
❌ Cherry-pick failed! [View Logs](workflow-run-url)
```

## ⚙️ Configuration

### Customization Options

You can modify the workflow to:

1. **Change reaction emojis**:
   ```yaml
   content: 'rocket'  # Instead of 'eyes' or '+1'
   ```

2. **Modify PR title format**:
   ```yaml
   --title "🍒 Cherry-pick: $PR_TITLE → $TARGET_BRANCH"
   ```

3. **Add auto-assign**:
   ```yaml
   --assignee ${{ github.event.comment.user.login }}
   ```

4. **Custom branch naming**:
   ```yaml
   CLEAN_BRANCH="cp-clean-$PR_NUMBER-$TARGET_BRANCH-$TIMESTAMP"
   ```

### Environment Variables

The workflow uses these internal variables:
- `TARGET_BRANCH`: Extracted from comment
- `PR_NUMBER`: Current PR number  
- `SUCCESS_COMMITS`: Commits without conflicts
- `CONFLICT_COMMITS`: Commits needing resolution
- `GH_TOKEN`: GitHub authentication

## 🛡️ Security & Permissions

### Required Permissions
- Repository `contents: write`
- Repository `pull-requests: write`

### Safety Features
- Branch existence validation
- Commit conflict pre-analysis
- Automatic error handling
- Safe merge commit detection

## 🐛 Troubleshooting

### Common Issues

**"Target branch not found"**
- Ensure the target branch exists in the repository
- Check branch name spelling in the comment

**"No commits to process"**
- PR might be empty or already merged
- Check if PR has any commits

**Workflow doesn't trigger**
- Ensure comment starts exactly with `/cherry-pick `
- Comment must be on a Pull Request (not Issue)
- Check repository permissions

### Debug Steps

1. **Check workflow logs**: Actions tab → Latest run → View logs
2. **Verify permissions**: Settings → Actions → General
3. **Test branch access**: Ensure target branch is accessible

## 🤝 Contributing

Feel free to:
- Report issues and bugs
- Suggest feature improvements  
- Submit pull requests
- Share usage feedback

### Development Setup
1. Fork this repository
2. Create feature branch
3. Test with your own PRs
4. Submit pull request

## feel free to use in your projects!

## 🙏 Credits

Created for seamless cherry-picking workflow automation. Inspired by the need for efficient hotfix and backport processes in collaborative development.

---

**⭐ Star this repo if it helps your workflow!**

*Made with Calude AI"
