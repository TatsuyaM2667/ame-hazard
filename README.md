# ame-hazard

Stream natural disasters as JSON lines (Japanese early warnings, USGS, GDACS, EONET).

世界の自然災害(緊急地震速報・地震・津波・噴火など)を JSON の行で流し続ける小さなコマンド。

- 動くところ: Linux(glibc / musl)・FreeBSD・macOS
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-hazard: 世界の自然災害を集め、JSON の行で流す(オペレーションスペースの「災害」と、災害の通知のため)。
ame-shell の起動と一緒に動き続ける(どこにいても通知するため)。速さが大事なので、日本の地震は
P2P地震情報の WebSocket(気象庁の緊急地震速報・震度・津波を数秒で中継)につなぎっぱなしにして、届いたらすぐ送る。
  {"k":"hz","ev":[…]}     今の一覧(全部。変わるたびに)
  {"k":"alert","lv":1|2,"ev":{…}}  通知するもの(hazard.notifyLevel。同じものは 1 回だけ)
  {"k":"here","lat":…,"lon":…}     現在地(天気と同じ決め方: 引数の場所、無ければ IP アドレスから。wttr.in)。
                                   都市の 3D 地図と、災害の地図の中心・近くの災害の通知に使う
ほかは取りに行く: USGS(M4.5 以上・2 分ごと)、GDACS(10 分ごと)、NASA EONET(30 分ごと)。
親が終わる(pipe が閉じる)と終わる。
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-hazard-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-hazard.git && cd ame-hazard
zig build -Doptimize=ReleaseSafe   # zig-out/bin/ame-hazard
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13
- 実行に要るもの: [ame-yatagarasu](https://github.com/TatsuyaM2667/ame-yatagarasu)(WebSocket を使うので、curl では代われない)

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/ame-hazard
```

```zig
const dep = b.dependency("ame-hazard", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("ame-hazard")); // コマンドを自分のものと一緒に入れる
exe.root_module.addImport("ame-hazard", dep.module("ame-hazard")); // 中の部品(hazard・weather・run)を @import("ame-hazard") で使う
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/ame-hazard.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
