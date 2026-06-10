# Quickdraw ⚡

**Achievement:** Close an issue within 5 minutes of opening  
**Target:** 1 issue closed within 5 minutes  
**Status:** ⬜ Not started

## Strategy

1. Open a pre-planned issue
2. Have the fix ready in a branch
3. Submit PR that closes it immediately

## Quickdraw Game Plan

```bash
# Step 1 — Open issue from template
# Create issue: "Fix broken link in README" (or similar trivial fix)

# Step 2 — Fix immediately
git checkout -b fix/readme-link
# edit the broken link
git add README.md
git commit -m "Fix broken link in README

Closes #1"
git push origin fix/readme-link

# Step 3 — Create PR referencing the issue
# PR body: "Closes #1"
```

## Requirements

- [ ] Issue opened first
- [ ] Fix committed within 5 minutes
- [ ] PR references issue with "Closes #N"
- [ ] PR merged

## Quick-Fix Ideas

- Fix a typo in README
- Update an outdated link
- Add a missing code comment
- Fix formatting in a markdown file
