[<img width="1322" alt="ER図" src="https://user-images.githubusercontent.com/4180319/118217266-12f19c80-b4b0-11eb-9761-326016bd7a5b.png">](https://user-images.githubusercontent.com/4180319/118217266-12f19c80-b4b0-11eb-9761-326016bd7a5b.png)
# ブログテーブル（blog）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | int(11) | | |
| client_id | クライアントID | bigint(20) | | |
| blog_title | ブログタイトル | varchar(100) | | |
| blog_description | ブログディスクリプション | varchar(500) | | |
| blog_keywords | ブログキーワード | varchar(500) | | |
| blog_author_name | ブログの著者名 | varchar(50) | | |
| blog_header_image | ブログヘッダー画像 | mediumblob | | |
| blog_header_image_ext | ブログヘッダー画像の拡張子 |varchar(10) | | |
| blog_favicon_image | ブログfavicon画像 | mediumblob | | |
| blog_favicon_image_ext | ブログfavicon画像の拡張子 | varchar(10) | | |
| blog_favicon180_image | ブログfavicon180画像 | mediumblob | | |
| blog_favicon180_image_ext | ブログfavicon180画像 | varchar(10) | | |
| blog_default_eye_catch_image | ブログデフォルトアイキャッチ画像 | mediumblob | | |
| blog_default_eye_catch_image_ext | ブログデフォルトアイキャッチ画像の拡張子  | varchar(10) | | |
| analytics_ua_code | アナリティクストラッキングID | varchar(50) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# ブログエントリーテーブル（blog_entry）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | int(11) | | |
| client_id | クライアントID | bigint(20) | | |
| blog_id | ブログID | bigint(20) | | |
| blog_entry_code | ブログエントリーコード | bigint(20) | | |
| title | 記事タイトル | varchar(200) | | |
| contents | 記事本文 | mediumtext | | |
| posting_date | 投稿日時 | datetime | | |
| seo_title | SEOタイトル | varchar(200) | | |
| seo_description | SEOディスクリプション | varchar(500) | | |
| seo_keywords | SEOキーワード | varchar(200) | | |
| slug | スラッグ | varchar(50) | | |
| eye_catch_image | アイキャッチ画像 | mediumblob | | |
| eye_catch_image_ext | アイキャッチ画像の拡張子 | varchar(10) | | |
| view_count | ビューカウント | bigint(20) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# クライアントテーブル（client）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | int(11) | | |
| client_code | クライアントコード | varchar(12) | | |
| client_name | クライアント名 | varchar(400) | | |
| mail_address | メールアドレス | varchar(500) | | |
| password | パスワード | varchar(60) | | |
| client_profile | プロフィール | mediumtext | | |
| client_profile_image | プロフィール画像 | mediumblob | | |
| client_profile_image_ext | プロフィール画像拡張子 |varchar(10) | | |
| client_copyright | コピーライト | varchar(50) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# ブログエントリー画像テーブル（blog_entry_image）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | | |
| blog_id | ブログID | bigint(20) | | |
| blog_entry_id | ブログエントリーID | bigint(20) | | |
| image_code | 画像コード | varchar(16) | | |
| image | 画像 | mediumblob | | |
| image_ext | 画像の拡張子 | varchar(10) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# クライアントオートログイン（client_auto_login）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | int(11) | | |
| client_id | クライアントID | bigint(20) | | |
| c_key | 認証キー | varchar(40) | | |
| expire | 有効期限 | datetime | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# ブログエントリーコードシーケンス（blog_entry_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | | |
| blog_id | ブログID | bigint(20) | | |
| sequence | 順序 | bigint(20) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# ブログカテゴリーコードシーケンス（blog_category_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | | |
| blog_id | ブログID | bigint(20) | | |
| sequence | 順序 | bigint(20) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# ブログカテゴリー（blog_category）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | int(11) | | |
| client_id | クライアントID | bigint(20) | | |
| blog_id | ブログID | bigint(20) | | |
| blog_entry_id | ブログエントリーID | bigint(20) | | |
| blog_category_master_id | ブログカテゴリーマスターID | bigint(20) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |

# ブログカテゴリーマスター（blog_category_master）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | int(11) | | |
| client_id | クライアントID | bigint(20) | | |
| blog_id | ブログID | bigint(20) | | |
| blog_category_code | カテゴリーコード | bigint(20) | | |
| blog_category_slug | カテゴリースラッグ | varchar(50) | | |
| category_name | カテゴリ―名 | varchar(200) | | |
| sort_order | 表示順序 | int(11) | | |
| created_at | 作成日時 | datetime | | |
| updated_at | 更新日時 | datetime | | |
