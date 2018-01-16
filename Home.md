# my-mixed-mining-pool
需要がありそうなので公開しました。    
HAProxyで何個ものプールをまぜまぜしたプールっぽいものです。    
現時点ではBitZeny専用です。    
落ちていないプールを自動選別します。    
初期diffは1に統一しています。

```bash
./minerd -q -a yescrypt -o stratum+tcp://160.16.138.81:11000 -p password -u User.Worker
```

# リストにあるプール
## 有効
- [みそスープール](https://soup.misosi.ru/index.php?page=dashboard)
- [寛永通宝](https://portal.bitzenypool.work/index.php?page=dashboard)
- [みずたまり](https://bitzeny.mizutamari.work/index.php?page=dashboard)
## 無効
- [Hoge Pool](https://hogepool.net/index.php?page=dashboard)
- [うさぎコイン発掘所](http://bunnymining.work/bitzeny/index.php?page=dashboard)
- [LAPool](https://lapool.me/bitzeny/index.php?page=dashboard)

# 注意点
- 自分用なので無保証です。
- 設定の更新に伴い、予告なく再起動します。予告しません。
- リストにあるプールの内、有効なプールには**全て**登録してから使って下さい。    
  登録していないプールが選ばれた時に採掘できません。
- 追加登録の要請は受け付けていません。気分で追加も削除もします。(専用鯖移行後に受け付けます)
- 同じユーザーでも別のプールに接続されることがあります。
- 止まっていたら教えて頂けると嬉しいです。

# 寄付
BitZeny: `Zenit4qqGtxWhMzsoEX95HwesaqbS3tRd2`    
総入金が1万ZNYを超えたら専用鯖を借りた上でプールの種類や通貨を増やします。    

# 連絡先
Twitter: `@2ndLesmi`
