## サーバー側プラグインについて

現在、このサーバーには活動をしやすくするプラグインが複数入っています。

### KMP-MinecraftAssistants

> http://forum.minecraftuser.jp/viewtopic.php?f=38&t=18970

様々な便利機能を追加するプラグイン。

`Shift` キーを押しながら

- **斧** で木を伐採すると一括で木を伐採
- **ツルハシ** で鉱石を採掘すると一括で鉱物を採掘
- **素手** でチェストを開けるとチェスト内の整理

ができます。

> 原木や鉱石で作られた建物もこれで壊すことができるので、他プレイヤーの家には間違っても使わないように！

### Lift

> https://dev.bukkit.org/projects/lift

エレベーターを作成できるようになるプラグイン。

詳しい作り方は初期スポーン地点のエレベーターを参照してください。

![](https://cdn.discordapp.com/attachments/282182205785112578/362969138626428928/2017-09-28_23.29.45.png)

### Stargate

> https://dev.bukkit.org/projects/stargate

各地を行き来できるゲートを追加するプラグイン。

ゲートの使い方は、右側にある看板を右クリックして行先を決定し、左側にあるボタンを押して起動。その後ゲートをくぐると移動できます。

ゲートを新たに設置してほしい方は管理人まで。

### DynMap

> https://dev.bukkit.org/projects/dynmap  
> https://github.com/webbukkit/dynmap/wiki

PCやスマートフォン上でサーバーの2D/3D地図が見られます。

> [http://tachikawa.maud.io:8123](http://tachikawa.maud.io:8123/)

ゲーム内チャットはこのページから見えるので、プライベートな内容は避けるなどよく注意してください。

ゲームにログイン中でなくても、最近ログインしたIPからのアクセスであればWebからの書き込みにもプレイヤー名が紐付けられます。

無関係なIPからの書き込みではIPアドレスを表示せず、プレイヤー名部分は `web-01` 等の表示になりました。

マーカーのadd/delete/listの権限を全プレイヤーに割り当てました。 https://github.com/webbukkit/dynmap/wiki/Commands#markers を参考にして下さい。

### ImageOnMap

> https://dev.bukkit.org/projects/imageonmap

```
/tomap <画像のURL>
```

で画像が地図として入手できます。[額縁](https://minecraft-ja.gamepedia.com/%E9%A1%8D%E7%B8%81) を使えば壁に張り付けることができます。

一枚当たりのサイズは `128x128` で、それ以上のサイズは複数枚に分かれます。その場合はサイズ分の額縁を貼って、左下に地図を貼ると展開して表示されます。

```
/tomap <画像のURL> resize
```

で自動で画像を `128x128` にリサイズしたものが手に入ります。

負荷対策のため、画像はプレイヤーあたり 150 枚です。

上限に達した場合、新たに画像を貼るためには不要になった画像の削除が必要です。

```
/maptool list
```

と打ち込むと自分の画像IDのリストを表示します。画像IDは `Map-3` のような形式で示されます。

このとき、

```
/maptool get <画像ID>
```

で再度該当する画像を地図として入手することができます。

```
/maptool delete-noconfirm <画像ID>
```

で画像を削除でき、これで新たに画像を追加できるようになります。

壁に大量の画像を貼りまくるとサーバーの負荷の原因になるので、ほた(はた)を3000枚貼ったりするのはご遠慮ください。

画像のアップロード先には [Gyazo](https://gyazo.com/ja) や [Imgur](https://imgur.com/) 、あとは Mastodon に一度投稿するなどがあります。

### NickNames

> https://dev.bukkit.org/projects/nicknames

```
/nick <ニックネーム>
```

でゲーム内チャットや `Tab` キー長押しでの自分の表示名を変更できます（頭上のは変わらず）。

ニックネームには日本語も使用することができます。

### Chairs

> https://dev.bukkit.org/projects/chairs

階段を椅子のように扱い、座ることができるようになります。

横に12列以上の階段には座ることができません。

### HeadsLite

> https://www.spigotmc.org/resources/headslite.15346/

`/head give` で自分の頭が手に入ります。

他のプレイヤーの頭が手に入る権限は本人の気分を害さないために用意していません。

### TrainCarts

> https://www.spigotmc.org/resources/traincarts.39592/  
> https://minecraft.gamepedia.com/Custom_servers/Bukkit/TrainCarts  
> https://github.com/bergerhealer/TrainCarts/wiki  
> http://wiki.eximradar.jp/index.php?TrainCarts%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88

トロッコの機能を拡張したりします。

### ElytraBooster

> http://forum.minecraftuser.jp/viewtopic.php?t=30388

特定のアイテム（このサーバーでは[火打ち石](https://minecraft-ja.gamepedia.com/%E7%81%AB%E6%89%93%E7%9F%B3)）を使用することでエリトラ装備時に加速/滑空ができるようになります。

### FarmProtect

> https://dev.bukkit.org/projects/farmprotect

着地時に畑を踏み抜いて荒らすことがなくなりました。

### EggCatcher

> https://dev.bukkit.org/projects/eggcatcher

- [スポーンエッグ](https://minecraft-ja.gamepedia.com/%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%B3%E3%82%A8%E3%83%83%E3%82%B0)が存在するMOBに卵を投げつけると50%の確率でスポーンエッグになります。
- 捕獲に失敗するとその卵は消費され、通常の確率でニワトリが生まれます。
- ウィザースケルトンは捕獲不可能な設定になっています。

### NoMeltSnow

> http://forum.minecraftuser.jp/viewtopic.php?t=4189

雪が溶けなくなります。

### PowerMining

> https://dev.bukkit.org/projects/powermining

![](https://lindwurm.neocities.org/img/craft/wiki/2017-10-31_20.37.42.png)

- 3x3x1 の範囲を一度に掘れるようになるツルハシ/シャベルの強化版、ハンマー/エクスカベーターを追加します。
- 木・石・鉄・金・ダイヤのツルハシ/シャベル（耐久値が最大まで修繕されている必要があります）の上下左右を同じ原料で囲んでクラフト可能です。

元のアイテム | 素材 | 生成物
---:|:---:|---:|
木のツルハシ/シャベル | [原木](https://minecraft-ja.gamepedia.com/%E5%8E%9F%E6%9C%A8) ※1 | Wooden Hammer/Excavator
石のツルハシ/シャベル | [石](https://minecraft-ja.gamepedia.com/%E7%9F%B3) ※2 | Stone Hammer/Excavator
鉄のツルハシ/シャベル | [鉄インゴット](https://minecraft-ja.gamepedia.com/%E9%89%84%E3%82%A4%E3%83%B3%E3%82%B4%E3%83%83%E3%83%88) ※3 | Iron Hammer/Excavator
金のツルハシ/シャベル | [金インゴット](https://minecraft-ja.gamepedia.com/%E9%87%91%E3%82%A4%E3%83%B3%E3%82%B4%E3%83%83%E3%83%88) ※3 | Golden Hammer/Excavator
ダイヤのツルハシ/シャベル | [ダイヤモンド](https://minecraft-ja.gamepedia.com/%E3%83%80%E3%82%A4%E3%83%A4%E3%83%A2%E3%83%B3%E3%83%89) ※3 | Diamond Hammer/Excavator

> ※1: クラフト時（木材）とは異なる  
> ※2: クラフト時（丸石）とは異なる  
> ※3: ブロックのほうではないので注意


- エンチャントもつけられます。
- `Shift` を押しながら掘ると強化前と同じ1x1x1だけ掘ることができます
    - ただし、ハンマー（強化ツルハシ）については一括採掘のほうが優先されます。これを回避するには、 `/mca qm 0` で一括採掘を一時的にオフにしてください。

### その他

その他プラグイン導入希望があれば拠点横の要望掲示板、もしくは直接 `hota_` か `coelacanth0715` までどうぞ。