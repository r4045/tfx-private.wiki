```
# 1. Tfx.csproj の <Version> を編集
# 2. commit
git add Tfx.csproj
git commit -m "chore: bump version to 1.0.0"

# 3. タグはcommitの後
git tag v1.0.0

# 4. ビルド
.\scripts\build-release.ps1

# 5. pushはタグも明示的に
git push origin main
git push origin v1.0.0
```