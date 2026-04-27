## About
Pixela は、[Patreon](https://www.patreon.com/pixe_la)による支援を受け付けています。

サポーターからの支援による資金は、Pixelaの開発や改修、維持のために使われます。


## Patreon とは？
[Patreon](https://www.patreon.com/)は、2013年から提供されているクラウドファンディングプラットフォームです。

Pixelaとは異なる、外部のWebサービスです。


## Patreonを使って支援する方法
PatreonによるPixelaの支援をしていただける場合、以下のような手順により支援が可能です。

1. [Patreon](https://www.patreon.com/)のアカウントを作成する
2. [Pixela の Patreon ページ](https://www.patreon.com/pixe_la)にある、 `Become a patron` ボタンを押し、手続きを進めてください。
3. `Thank you for your support !!` というページが表示されたら、支援登録は完了です。

## 支援の見返りは何かありますか？
PatreonによるPixelaの支援登録が完了したら、Patreonアカウントに登録されているメールアドレス宛にメールが自動送信されます。（どのプランでの支援登録でもメールが送信されます。）

このメールには、`thanks-code` という、特別なコードが記載されています。

このコードを、Pixelaの `User` 登録情報に設定することで、いくつかの限定機能を利用することができます。例えば以下のようなリクエストです:

```sh
$ curl -X PUT https://pixe.la/v1/users/a-know -H 'X-USER-TOKEN:yourtoken' -d '{"thanksCode":"ThisIsThanksCode"}'
```

## 利用可能になる限定機能はどのようなものですか？
2026-04-27 時点で、有効な `thanks-code` が設定されているユーザーだけが利用可能な機能は、以下の通りです。

- 以下のAPIが利用可能になります。
  - [POST /v1/users/\<username\>/graphs/\<graphID\>/pixels](https://pixela-docs.hatenablog.com/entry/batch-post-pixels)
  - [GET /v1/users/\<username\>/graphs/\<graphID\>/analyze](https://docs.pixe.la/entry/get-ai-analysis)
- 以下のページにおいて、Pixela Supporter であることを示すバッジが表示されます。
  - [各グラフの詳細ページ](https://docs.pixe.la/entry/get-graph-html)
  - [ユーザープロフィールページ](https://docs.pixe.la/entry/get-profile)
- 以下のページにおいて、広告が非表示になります。
  - [各グラフの詳細ページ](https://docs.pixe.la/entry/get-graph-html)
  - [ユーザープロフィールページ](https://docs.pixe.la/entry/get-profile)
- 一部のAPIにおいて、25%の割合でリクエストがリジェクトされる仕様が無効化されます。
- [ユーザープロフィールページ](https://docs.pixe.la/entry/get-profile) において、以下の情報が表示されるようになります。
  - `title`
  - `aboutURL`
  - プロフィールページのPV数の推移グラフ
  - 投稿Pixel数の推移グラフ
- すべての期間で [Retina](https://docs.pixe.la/entry/get-a-retina) が表示可能になります。
  - Retinaは以下のページ内ツールチップでも表示されます。
      - [ユーザープロフィールページ](https://docs.pixe.la/entry/get-profile)
      - [各グラフの詳細ページ](https://docs.pixe.la/entry/get-graph-html)
- 以下のページにおいて、グラフのページングが可能になります。
  - [各グラフの詳細ページ](https://docs.pixe.la/entry/get-graph-html)
- [ユーザープロフィールページ](https://docs.pixe.la/entry/get-profile)に任意のグラフを表示させなくするためのパラメータである、`Graph` の `isSecret` が有効になります。
  - この機能を利用するためには、あらかじめ[グラフ定義を更新](https://docs.pixe.la/entry/put-graph)し、`isSecret` に `true` を設定しておく必要があります。
- 各 Pixel の `optionalData` を生成されるSVGデータに含めるための `Graph` のプロパティ `publishOptionalData` が有効になります。
- 各グラフを表示する（ `GET` する）だけでその日の値を increment / decrement することができる `Graph` のプロパティ `selfSufficient` が有効になります。

## ご注意いただきたいこと
Patreonによる支援登録は、あくまで開発チームに対する支援であることをご理解ください。`thanks-code` そのもの、および `thanks-code` を Pixela で利用することによりあなたが得られるアドバンテージは、あくまでボーナスであることを理解してください。これらのことに同意ができる人だけがパトロンになっていただけたらと思います。

## FAQ
- Q. 支援を止めた場合はどうなりますか？
  - A. PixelaはPatreonと自動連携されているため、支援を止めた時点で限定機能は利用できなくなります。返金ポリシーなどについては、Patreonの仕様に準じます。
- Q. 一度支援を止めたあとに、再度支援を再開することはできますか？
  - A. 可能です。
- Q. Patreonの機能で支援額を変更することができるのですが、変更した場合に問題はありますか？
  - A. 問題はありませんが、それによりPixelaの特典が変わることは今のところ予定していません。
- Q. 私は複数のPixelaユーザーを所持しています。それらのユーザー間で `thanks-code` を共用してもいいですか？
  - A. 問題ありません。
- Q. 私はある組織や会社に所属しています。私が支援することで得た `thanks-code` を組織内で共用してもいいですか？
  - A. ロゴ/アイコンサポーターとして支援登録した場合には、共用することができます。