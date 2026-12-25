# Annictim

Annictの非公式Androidアプリです

Home | Record | Profile
---- | ---- | ----
<img src="images/home.png" width="300"> | <img src="images/record.png" width="300"> | プロフィール画面の画像はリポジトリ内の `images/profile.png` に保存しています。

Detail |
---- |
<img src="images/detail.png" width="300"> | 


## development
## How to setup
create `local.properties`

```
clientID=YOUR_CLIENT_ID
clientKey=YOUR_CLIENT_KEY
```

put `local.properties` to root directory.

### Create schema.json
```
apollo-codegen download-schema ANNICT_GRAPHQL_ENDPOINT --output infra/src/main/graphql/com/okysoft/infra/schema.json --header "Authorization: Bearer YOUR_OUTH_TOKEN"
```

## Contributors
* HisakazuUnisuga
