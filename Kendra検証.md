## マネジメントコンソールでの操作方法

Step 2. Add data sourcesまで実行すれば良さそう。  
https://aws.amazon.com/jp/builders-flash/202302/kendra-search-system/

## 検索周り

マネジメントコンソールで検索するにはこの画面を開く  
https://us-east-2.console.aws.amazon.com/kendra/home?region=us-east-2#indexes/bd79eb37-55f9-443e-af0b-fb4f2c85fc51/search

下記で検索対象先のS3を確認することが可能「Data source bucket」  
https://us-east-2.console.aws.amazon.com/kendra/home?region=us-east-2#indexes/bd79eb37-55f9-443e-af0b-fb4f2c85fc51/datasources/details/f7516854-ebe4-4e9c-92ad-7d6b7a9b2486

バケットの存在確認
```
aws s3 ls s3://amazon-kendra-sample-docs-us-east-2

kendraからS3を作成すると、kendra管理のS3が作成されAccessPointAliasがfalseでコンソールから見れない状態になっている。
{
    "BucketRegion": "us-east-2",
    "AccessPointAlias": false
}
```




## FAQ
### Kendraの設定項目、AWS IAM Identity CenterディレクトリからIDを確認する とは？

#### 概要

Step 3.を設定する場合に出てくる項目。特にしなくても利用はできそうなのでスキップする。　　  
（旧称：AWS Single Sign-On）でAWSリソースへのアクセスを一元管理するサービス

#### 何をするか？

- ユーザーの作成 (itoi-test)
- グループの作成 (itoi-test)
- 

### 観測点

- 普通にIAMを作成するのとは何が違うのか？
- IAMのユーザーと関連づけることは可能か？