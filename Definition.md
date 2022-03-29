# Definition :warning:

knoQが扱う概念や用語を説明する。

knoQは`traP`と`OSS`の2つのバージョンを扱う予定である。traPはサークル向けであり、OSSは一般向けである。それぞれの違いは以下に示す。

| version | 対象 | 位置づけ |    認証     |
| :-----: | :--: | :------: | :---------: |
|  traP   | traP | 本番環境 | traQ OAuth  |
|   OSS   | 一般? |  その他  | google OIDC（予定） |

断りがない場合は、`traP` を扱うものとする。

現状は，traPが `production` という名前になっている．
ソースコード上では Architecture上の usecase に存在する．
OSSに関しては， `common` が位置する予定だが， common 自体は何もない．
一応，google OIDCの断片は `infra/google` にある．

## relation
### 簡略図
[[images/relation_simple.jpg|alt=schema]]

### スキーマ図
[[images/information_schema.png|alt=schema]]
