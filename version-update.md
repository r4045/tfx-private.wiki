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
---
## リリース手順(自動)

`v` で始まるタグを push すると、GitHub Actions(`.github/workflows/release.yml`)が exe をビルドして Release を自動で作成する。

### 1. バージョンを上げる

`Tfx.csproj` の `<Version>` を新しいバージョンに書き換える。

```xml
<Version>1.10.0</Version>
```

必要に応じて `CHANGELOG.md` に `## 1.10.0` の見出しで変更内容を書いておく。この見出しがあると、その内容が Release の説明文に使われる。

### 2. commit して main に push

```powershell
git add .
git commit -m "Bump version to 1.10.0"
git push origin main
```

### 3. タグを作って push

```powershell
git tag v1.10.0
git push origin v1.10.0
```

これで Actions が動き、以下を自動で行う。

1. タグと `Tfx.csproj` の `<Version>` が一致するか確認(不一致ならエラーで停止)
2. テスト実行(失敗したら Release は作らない)
3. `scripts\build-release.ps1` で単体 exe をビルド
4. `tfx-for-windows-<version>-win-x64.exe` を添付して Release を公開

進行状況はリポジトリの **Actions** タブで確認できる。

### 手動で実行する場合

既存のタグで Release を作り直したいときや、タグの push で動かなかったときは手動で実行する。

1. リポジトリの **Actions** → 左の **release** を開く
2. **Run workflow** を押し、tag に `v1.10.0` のように入力して実行

同じタグの Release がすでにある場合は、新しく作らず exe だけ差し替える。

> [!NOTE]
>