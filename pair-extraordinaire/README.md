# Pair Extraordinaire 🤝

**Achievement:** Create a co-authored commit in a merged PR  
**Target:** 1 merged co-authored PR  
**Status:** ⬜ Not started

## Strategy

Pair with a collaborator. Use `Co-authored-by` trailers in commits.

## Co-Author Commit Format

```bash
git commit -m "Add feature implementation

Co-authored-by: Name <email@example.com>"
```

## Example Pull Request

Feature: Add contribution guidelines

```bash
git checkout -b feat/contributing-guide
# write CONTRIBUTING.md
git add CONTRIBUTING.md
git commit -m "Add CONTRIBUTING.md with community guidelines

Co-authored-by: Collaborator <collaborator@example.com>"
git push origin feat/contributing-guide
```

## Checklist

- [ ] Real collaborator added as co-author
- [ ] PR description mentions collaboration
- [ ] PR merged with co-authored commit preserved
