How to release a new version of the code:

```
# Commit changes
git add changedFile
git commit -m "Bump version to v(versionNumber)"

# Create and push new tag
git tag v(versionNumber)
git push origin main
git push origin v(versionNumber)
```
