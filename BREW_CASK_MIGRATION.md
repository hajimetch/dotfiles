# /Applications のアプリを Homebrew cask 管理に移す手順

別の Mac（仕事用など）で、既存アプリを消さずに Homebrew cask の管理下へ移し、Brewfile を書き出すための手順書です。
Claude Code に「`~/dotfiles/BREW_CASK_MIGRATION.md` を読んで、この手順で進めて」と渡せば同じ作業ができるように書いています。

> このファイルは dotfiles リポジトリ（`~/dotfiles`、**公開リポジトリ**）の直下にあります。特定の Mac のアプリ一覧・パス・会社名などはここに書き足さないでください。

---

## 0. 守ること（ユーザーの指示）

1. 既存アプリは `brew install --cask --adopt` で取り込む。**削除・再インストールはしない**（設定とライセンスを残すため）。
2. **変更を伴う操作の前は、必ず対象の一覧を見せてユーザーの確認を取る。**
3. App Store のアプリは対象外。別枠で一覧だけ示し、触らない（`mas` を使うかは別途判断）。
4. adopt が失敗したら **報告するだけ**。勝手に再インストールしない。
5. 管理者パスワードはユーザーが入力する（Claude は入力しない）。
6. Brewfile を書く前に、保存場所をユーザーに確認する。
7. 最後に 5 章の確認をしてから報告する：移行したアプリ／失敗したアプリと理由／対象外にしたアプリ／Brewfile の場所。

---

## 1. 最初に確認すること（仕事用 Mac では特に重要）

どれか一つでも当てはまらなければ、作業を進める前にユーザーに相談してください。

| 確認 | コマンド | 理由 |
|---|---|---|
| 管理者権限がある | `id -Gn \| grep -w admin` | adopt は内部で `sudo chgrp` を使うため、管理者でないと取り込めない |
| 会社の MDM 管理下か | `profiles status -type enrollment`、`ls /Applications \| grep -iE 'jamf\|intune\|kandji\|self service\|company portal'` | 会社が配布・更新しているアプリ（Office、Zoom、Chrome、セキュリティソフト、VPN など）を cask で上書きすると MDM と衝突したりライセンスが外れたりする。**MDM 配布のアプリは App Store と同じく対象外**にする |
| 会社が Homebrew を許可しているか | ユーザーに確認 | ポリシー違反を避ける |
| Homebrew の場所 | `brew --prefix` | Apple Silicon は `/opt/homebrew`、Intel は `/usr/local`。コマンドにパスを決め打ちしない |
| Homebrew のバージョン | `brew --version` | 下の注意点は Homebrew 7 系での挙動。違う場合は `brew help` などで確かめ直す |

---

## 2. 棚卸し

```zsh
brew list --cask
cd /Applications
for a in *.app; do
  p="/Applications/$a"
  mas=no; [ -d "$p/Contents/_MASReceipt" ] && mas=MAS
  bid=$(defaults read "$p/Contents/Info" CFBundleIdentifier 2>/dev/null)
  ver=$(defaults read "$p/Contents/Info" CFBundleShortVersionString 2>/dev/null)
  team=$(codesign -dv "$p" 2>&1 | sed -n 's/^TeamIdentifier=//p')
  printf '%s\t%s\t%s\t%s\t%s\n' "$a" "$mas" "$bid" "$ver" "$team"
done
ls ~/Applications 2>/dev/null
```

- **すでに cask で入っているアプリ**（`brew list --cask` に出るもの）は移行済みなので、分類から外す。一覧には「移行済み」として件数だけ示す。
- **分類の前に cask の情報を最新にする。** `HOMEBREW_NO_AUTO_UPDATE=1` を付けたまま調べると、古いキャッシュの版や `app` 名で判定してしまう（例：「cask の方が古いのでダウングレードになる」「cask は前のメジャー版の `.app` 名」と誤判定した）。最初に `brew update` を 1 回実行し、`HOMEBREW_NO_AUTO_UPDATE=1` はその後の作業中だけ付ける。
- 対応する cask を探す：`brew search --cask <名前>`、詳細は `brew info --cask --json=v2 <token> | jq '.casks[] | {token, version, auto_updates, artifacts: [.artifacts[] | keys[0]]}'`
- cask 側の `app` 名と、実際の `.app` 名が一致しているかを確認する（例：`Alfred 6.app` のようにバージョン付きの名前もある）。
- **名前が似た別アプリの cask に注意する。** cask の `name`・`homepage` と、アプリの Bundle ID・TeamIdentifier を見比べる（例：`gemini` は MacPaw の重複ファイル検索アプリで、Google の Gemini は `google-gemini`）。トークンが別名になっていることもある（例：Todoist は `todoist-app`）。
- **pkg の cask（A2）は、入っている版と cask の版を比べる。** cask の方が古いと、入れ直しでダウングレードになる。ユーザーに確認するときは、その旨も伝える。

### 分類

| 区分 | 条件 | 扱い |
|---|---|---|
| **A1：adopt できる** | cask の成果物が `app`。かつ cask が `auto_updates true` であるか、入っているバージョンが cask と一致する | `--adopt` で取り込む |
| **A1'：バージョン不一致** | `auto_updates` ではなく、バージョンが cask と違う | アプリ内で更新して一致させてから adopt する。合わなければ保留して報告する |
| **A2：pkg の cask** | 成果物が `pkg`（Office、Zoom、Google Drive、Karabiner、OneDrive など） | adopt できない。入れるには**再インストール**になるので、メリット・デメリットを説明し、ユーザーが望む場合だけ別に実行する |
| **B：cask がない** | 検索しても見つからない | 対象外として報告する |
| **C：App Store** | `_MASReceipt` がある | 触らない。一覧だけ示す |
| **D：MDM 配布・OS 付属** | 会社配布・Apple 純正 | 触らない |

重複するアプリ（同じ用途のアプリが二つある、古い版が残っているなど）があれば、整理するかをユーザーに聞く。

---

## 3. 実行（A1：adopt）

### 必ず Terminal.app で実行する

- Claude アプリのターミナルや、バックグラウンドの Bash から実行すると、macOS の **App Management（TCC）** に止められ、`Operation not permitted` で失敗する。
- `sudo` もパスワードを入力できないので失敗する。
- Claude はスクリプトを作業用ディレクトリに書くだけにし、**ユーザーが Terminal.app で実行**して結果を貼ってもらう。
- 更新・adopt の対象に iTerm が含まれるときは、iTerm ではなく Terminal.app から実行する。
- **Terminal.app にも「アプリ管理」の権限が要る。** 権限がないと、adopt が `chgrp: ... Operation not permitted` で全件失敗する（`sudo` でも同じ）。ユーザーに「システム設定 → プライバシーとセキュリティ → アプリ管理」で Terminal.app をオンにしてもらい、**Terminal.app を開き直してから**再実行する。失敗した cask は brew が後片付けするので、アプリはそのまま残り、再実行できる。
- 対象に Claude アプリ自身が含まれるときは、実行中に Claude を終了してもらうことになる。実行の手順と、終わったら Claude を開き直して結果を伝えてもらうことを、**終了してもらう前に**すべて伝えておく。
- 再実行に備えて、スクリプトは `brew list --cask "$c"` で入れ終わった cask を飛ばすようにしておく。
- 単発のコマンドを案内するときも `HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1` を付ける。付けないと、自動の `brew cleanup` が走り、formula の古い版などが消える。

### スクリプトの雛形

```zsh
#!/bin/zsh
# 使い方: zsh adopt.sh   （Terminal.app で）
S="${0:A:h}"
: > "$S/adopt_result.tsv"; : > "$S/adopt.log"
echo "管理者パスワードを入力してください（adopt に必要です）"
sudo -v || exit 1
( while true; do sudo -n true; sleep 50; done ) 2>/dev/null &
KEEP=$!
export HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1 HOMEBREW_NO_ENV_HINTS=1
for c in TOKEN1 TOKEN2 TOKEN3; do   # ← 確認済みの cask 名に置き換える
  echo "########## $c" | tee -a "$S/adopt.log"
  brew install --cask --adopt "$c" 2>&1 | tee -a "$S/adopt.log" | grep -E '^(==>|Error|Warning: [^T])'
  rc=${pipestatus[1]}
  printf '%s\t%s\n' "$c" "$rc" | tee -a "$S/adopt_result.tsv"
done
kill $KEEP 2>/dev/null
echo DONE | tee -a "$S/adopt_result.tsv"
```

- 実行前に対象のアプリを終了してもらう（`pgrep -fl "/Applications/<名前>.app"` で確認）。
- 失敗した cask は `adopt.log` の `Error:` 行を読んで理由を報告する（多いのはバージョン不一致）。
- **adopt でも cask のファイルはダウンロードされる。** 配布元のサーバーが途中で接続を切ると（`curl: (56) Recv failure: Connection reset by peer`）失敗する。版の問題ではないので、時間や回線を変えて同じコマンドで試し直す。

### A2（pkg の再インストール）をする場合

上の雛形で `--adopt` を外し、次の点を変える。

- 実行前に対象アプリが起動していないかチェックし、起動していたら止める。
- 1 件ずつ実行し、終わるたびに `read -r` で一時停止する。権限の許可（入力監視、フルディスクアクセス、ネットワーク拡張など）をその場で行ってもらうため。
- 失敗したら `break` して止める。
- 終わったら、同期系（Google Drive、OneDrive など）が再開しているか、権限が必要なアプリの許可が戻っているかを確認してもらう。

### Office（Excel／PowerPoint／Outlook／OneNote など）の再インストールが失敗するとき

**症状**：`installer: The upgrade failed.`（「パッケージ…からスクリプトを実行中にエラーが起きました」）で止まる。再起動しても直らない。1 本目（例：Word）は通り、2 本目から失敗することがある。

**原因の確かめ方**：`/var/log/install.log` で次の 2 行が出ていれば、これに当たる。

```
./postinstall: Licensing helper: Cannot confirm com.microsoft.office.licensingV3.helper is unregistered (status 0)
./postinstall: Licensing helper: Cannot stop V3; restoring the previous service state
```

- 各 Office の pkg に含まれるライセンス部品（`Office16_all_licensing.pkg`）の `postinstall` は、ライセンス用ヘルパーを入れ替える前に `launchctl bootout` で外し、`launchctl print` が 113（登録なし）を返すことを確かめる。
- ヘルパーが登録されたまま残る環境では、この確認が通らずに失敗扱いになる。インストーラは元に戻すので、アプリはそのまま使える。
- **ライセンスの問題ではない。** 会社アカウントのサインイン情報はユーザー側に保存されていて、入れ直しても消えない。

**回避策**：1 本ごとに、Terminal.app で**インストールの直前にヘルパーを外し、消えたことを確かめてから**入れる。

```zsh
L=com.microsoft.office.licensingV3.helper
D=/Library/LaunchDaemons/$L.plist
sudo launchctl bootout "system/$L"; sleep 2
sudo launchctl print "system/$L" >/dev/null 2>&1; echo $?   # 113 なら消えている
# 113 のときだけ実行する（113 でなければ入れずに止める）
HOMEBREW_NO_AUTO_UPDATE=1 brew install --cask microsoft-excel
# 入れ終わったら、ヘルパーが登録されているか確かめる。0 でなければ登録し直す
sudo launchctl print "system/$L" >/dev/null 2>&1 || {
  sudo launchctl enable "system/$L"; sudo launchctl bootstrap system "$D"; }
```

- インストールのたびに pkg がヘルパーを登録し直すので、**1 本ごとに外し直す**。
- 一部の pkg（OneNote など）はヘルパーを登録し直さない。最後の「登録し直す」処理を必ず入れる。
- スクリプトにするときは、Ctrl-C で止めても最後の登録し直しが走るよう、`trap '…' EXIT` と `trap 'exit 130' INT TERM` を併せて設定する。
- Office のアプリは Word も含めてすべて終了しておく。1 本終わるごとに止まるようにし、最初は 1 本だけで試す。
- 終わったら、各アプリを開いて会社アカウントのライセンスが有効かを確認してもらう。

---

## 4. Brewfile

- **書き出し先は必ずユーザーに確認する。** `~/dotfiles/brew/.brew/Brewfile`（`~/.brew/Brewfile` からリンク）は個人用の Mac のもの。仕事用 Mac で同じ場所に `--force` で書き出すと、**個人用の Brewfile を上書きしてしまう**。
  - 例：`~/dotfiles/brew/.brew/Brewfile.work` に書き出すか、dotfiles の外に置く。
  - 仕事用のアプリ一覧を公開リポジトリにコミットしてよいか（会社のツールが分かってしまわないか）は、ユーザーに判断してもらう。
- 逆に、個人用の Brewfile で `brew bundle install` を実行すると、個人用のアプリが仕事用 Mac に入る。
- コマンド：`HOMEBREW_NO_AUTO_UPDATE=1 brew bundle dump --file=<確認した場所> --force --no-mas`
  - zsh では `--file=~/...` の `~` が展開されない。`--file="$HOME/..."` と書くか、`~/.Brewfile` なら `--global` を使う。
  - VS Code の拡張機能（`vscode` 行）も既定で含まれる。不要なら `--no-vscode`。
  - 書き出したら `tap` / `brew` / `cask` / `vscode` の件数を数えて報告する。

---

## 5. 作業後の確認（報告の前に）

```zsh
export HOMEBREW_NO_AUTO_UPDATE=1
brew list --cask | wc -l                      # 移行前の件数＋取り込んだ件数になっているか
brew outdated --cask --greedy-auto-updates    # 空なら全件が cask の版と一致
P=$(brew --prefix)
find "$P/bin" /usr/local/bin /usr/local/cli-plugins /usr/local/share/zsh/site-functions \
  -maxdepth 1 -type l ! -exec test -e {} \; -print 2>/dev/null   # リンク切れがないか
grep -cE '^cask ' <Brewfile の場所>            # Brewfile の cask 数が brew list --cask と合うか
```

- 失敗・保留にした cask が `brew list --cask` に**入っていない**ことも確かめる（中途半端に記録だけ残っていないか）。
- 権限が必要なアプリ（Karabiner、セキュリティソフト、同期アプリ、画面収録を使うアプリなど）と、常駐サービスを持つアプリ（Docker など）は、ユーザーに開いてもらい、動くこと・許可が戻っていることを確認してもらう。
- 確認できなかった項目は、報告に「未確認」と書く。

---

## 6. 注意点（前回の作業で分かったこと）

- **Finder の `delete`（osascript）でシンボリックリンクを消さない。** リンク先の実体がゴミ箱に入る。リンクは Terminal.app で `[ -L "$p" ] && sudo rm "$p"` のように、リンクであることを確かめてから消す。
- **信頼されていない tap の formula／cask は黙って無視される。** `brew uninstall <名前>` が何もしないときは、`brew uninstall <user>/<tap>/<名前>` のように完全な名前で指定する。1 件だけ信頼するなら `brew trust --cask <tap>/<名前>`。
- **Homebrew 7 の `brew upgrade` は、`auto_updates` の cask も既定で更新する。** 止めたいときは `HOMEBREW_NO_UPGRADE_AUTO_UPDATES_CASKS=1`。更新が必要かどうかは、実際の `.app` のバージョンで判定される。
- `brew upgrade` を引数なしで実行すると formula もまとめて更新される。cask だけ更新したいときは `brew upgrade --cask <token...>` と名前を指定する。
- `HOMEBREW_NO_AUTO_UPDATE=1` を付けると、作業の途中で cask の定義が更新されず、対象が増えない。
- **VS Code の拡張機能パック（Azure など）を削除すると、それに依存する拡張機能も一緒に消える。** 消す前に `code --list-extensions --show-versions` で依存関係を見て、一覧を示してから実行する。
- Apple Silicon の Mac に Intel 時代の Homebrew の残骸（`/usr/local/bin` などのリンク切れ）があることがある。`find /usr/local/bin /usr/local/share/zsh/site-functions -type l ! -exec test -e {} \; -print` で探し、一覧を示してから片付ける。古い `_brew` のリンク切れは、zsh の補完が初期化されない原因になる。
- **Office の pkg cask の再インストールが「スクリプトを実行中にエラー」で失敗するときは、ライセンス用ヘルパーの入れ替えで止まっている。** 3 章の「Office の再インストールが失敗するとき」の回避策を使う。
- **pkg の cask を入れ直すと、`~/Library/Caches/Homebrew/downloads` に数 GB 溜まる**（Office は 1 本 1〜1.4GB）。通常の `brew cleanup` では、入っている版のダウンロードは残る。全部消すなら `brew cleanup --prune=all`（同じ版を入れ直すときは、またダウンロードが必要になる）。

---

## 7. 運用（移行後）

コマンドには `HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1` を付ける（3 章参照）。cask の定義を新しくしたいときだけ、先に `brew update` を実行する。

- 状況の確認：`HOMEBREW_NO_AUTO_UPDATE=1 brew outdated --cask --greedy-auto-updates`
- 更新：`HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1 brew upgrade --cask <token...>`
  - Terminal.app で実行し、対象のアプリは先に終了する。iTerm が対象なら iTerm からは実行しない。
  - `--cask` を付けないと formula もまとめて更新される（6 章）。
  - 更新で外れた常駐サービス（Docker、DaisyDisk、Sourcetree など）は、アプリを次に起動したときに入れ直され、権限の許可を求められることがある。
- 新しいアプリは最初から `HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1 brew install --cask <token>` で入れ、Brewfile を書き出し直す。
- Brewfile には名前しか書かれないので、アプリを更新しても Brewfile は変わらない。追加・削除したときだけ書き出し直せばよい。
- **アプリ側の自動更新に任せてよい。** brew の管理からは外れず（`brew uninstall --cask` はそのまま使える）、最新なら `brew upgrade` の対象にもならない。pkg の cask（Office、Zoom など）は、brew がアプリ自身による更新を把握しないことがあるので、各アプリの更新機能に任せる。

### 削除は AppCleaner ではなく brew で

cask で管理しているアプリを AppCleaner（や Finder でゴミ箱に入れる）で消すと、brew 側に「入っている」記録が残る。

- `brew list --cask` や `brew bundle dump` の Brewfile に残り、別の Mac で `brew bundle` すると再び入ってしまう。
- `brew upgrade` で存在しないアプリを更新しようとしてエラーになることがある。
- pkg の cask は、常駐プログラムやインストール記録（pkgutil の receipt）が残りやすい。cask の `uninstall` 手順を AppCleaner は知らない。

消し方：

| 目的 | コマンド |
|---|---|
| アプリだけ消す（設定は残す） | `brew uninstall --cask <token>` |
| 設定・キャッシュも消す（AppCleaner 相当） | `brew uninstall --cask --zap <token>` |
| AppCleaner で消してしまった後、記録だけ消す | `brew uninstall --cask --force <token>` |

消したあとは Brewfile を書き出し直す。AppCleaner は、brew で管理していないアプリ（App Store、cask がないもの）を消すときに使う。
