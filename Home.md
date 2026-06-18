# Tfx私的改造版

自分にあったファイラーがなかなか見つからない中、本家のコンセプトに共感したので
forkして使わせて貰っています。感謝です。
カスタマイズして自分好みになりました。


## 本家からの改造点
- 設定アイコンから機能一覧ダイアログ表示
- ファイルペインの右クリックメニューをwindows標準に変更
- ファイルペインのShift+右クリックでTfx標準メニューを表示
- システム、ファイルペイン、Terminalで各々フォント設定
- ファイルペインで何もないところをダブルクリックで親フォルダに移動
- 中クリックで別タブで表示
- ファイルペインのShift, Ctrl + 十字キーの挙動をエクスプローラに合わせた
- ピン留めを廃止しBookmark化
  - Bookmarkダイアログを表示し、ショートカットキーで指定されたフォルダに移動
- タブのピン留め
  - タブをピン留めした場合、そのからの移動は新規タブで行い、対象タブのフォルダ位置は固定される。
  - 「タブを閉じる」もキャンセル
- ファイルペインのキー移動
  - エクスプローラモード
  - Vimモード
<table>
<tr>
  <th>移動</th>
  <th>説明</th>
  <th>操作</th>
  <th>説明</th>
</tr>
<tr>
  <td><code>j</code> / <code>k</code></td>
  <td>上下移動</td>
  <td><code>a</code></td>
  <td>新規ファイル</td>
</tr>
<tr>
  <td><code>h</code> / <code>l</code></td>
  <td>親ディレクトリ / 開く</td>
  <td><code>n</code></td>
  <td>新規ディレクトリ</td>
</tr>
<tr>
  <td><code>g</code> / <code>G</code></td>
  <td>先頭 / 末尾</td>
  <td><code>c</code> / <code>x</code> / <code>p</code></td>
  <td>コピー / カット / 貼り付け</td>
</tr>
<tr>
  <td></td>
  <td></td>
  <td><code>v</code></td>
  <td>（空き＝Visual Select 予約）</td>
</tr>
</table>


- ショートカットコマンド追加
<table>
<tr>
  <th>コマンド名</th>
  <th>説明</th>
</tr>
<tr>
  <td><code>moveClipboard</code></td>
  <td>クリップボードにあるパスへ移動</td>
</tr>
<tr>
  <td><code>openExplorer</code></td>
  <td>現在のフォルダを Explorer で開く</td>
</tr>
<tr>
  <td><code>pathToClipboard</code></td>
  <td>現在のフォルダ、または現在選択されているファイルのパスをクリップボードへ登録</td>
</tr>
<tr>
  <td><code>openBookmarkDialog</code></td>
  <td>Bookmark ダイアログを開く</td>
</tr>
<tr>
  <td><code>addBookmark</code></td>
  <td>bookmarkに追加するためのダイアログ表示</td>
</tr>
</table>