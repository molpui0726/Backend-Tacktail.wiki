# API設計
| メソッド | エンドポイント | 機能 | その他 |
| ---- | ---- | ---- | ---- |
| POST | /accounts | ユーザーの新規追加 | bodyにname, passwordを含める <br> nameは1文字以上で20文字以下 |
| POST | /login | ユーザー名とパスワードでログインする | bodyにname, passwordを含める　<br> cookieにjwtを付加して返す |
| GET | /login | ログイン状態を判定する |  |
| GET | /profiles?page=2&limit=20 | (ページ数と上限数で指定した) すべてのユーザーの自己紹介情報を取得する | pageとlimitがない場合は全レコードを取得する |
| GET | /profiles/{name} | ユーザ名で指定したユーザーの自己紹介情報を取得する | {name}にはユーザ名を指定する |
| POST | /profiles | ユーザーの自己紹介情報を作成・更新する | bodyにintroduction, icon_num, (github_url, x_urlは任意) を含める <br> introductionは1文字以上で200文字以下 |
| POST | /answers | アンケート結果を保存する | bodyにanswerを含める |
| GET | /products?page=2&limit=20 | (ページ数と上限数で指定した) すべての自信のある成果物情報を取得する | pageとlimitがない場合は全レコードを取得する |
| GET | /products/{user_name} | ユーザ名で指定したユーザーの自信のある成果物情報を取得する | {user_name}にはユーザ名を指定する |
| POST | /products | 自信のある成果物情報を作成・更新する | bodyにtitle, url, (descriptionは任意) を含める <br> titleは1文字以上で50文字以下 <br> descriptionは1文字以上で200文字以下 |
| GET | /comments/{product_id} | 成果物IDで指定したすべてのコメント情報を取得する | {product_id}には成果物IDを指定する |
| POST | /comments | 成果物IDに対するコメントを作成する | bodyにproduct_id, message を含める <br> messageは1文字以上で100文字以下 |

*POST /login以外のすべてのPOSTを用いるエンドポイント、および、GET /loginのエンドポイントは、ログイン状態でないと使えない


# DB設計

## accountsテーブル
| カラム | その他 |
| ---- | ---- |
| id | プライマリー |
| name | ユニーク, not null |
| password | not null |
| answer | アンケート結果のグループ (絶対ここに入れるべきではない気がする) |