## マネジメントコンソールでの操作方法

Step 2. Add data sourcesまで実行すれば良さそう。基本的には下記に従って準備をする。  
https://aws.amazon.com/jp/builders-flash/202302/kendra-search-system/

検索対象のS3の作成  
```
aws s3 mb s3://itoi-test-search-kendra
wget https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/dynamodb-dg.pdf -O DynamoDB.pdf
wget https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/lambda-dg.pdf -O Lambda.pdf
wget https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-ug.pdf -O VPC.pdf
wget https://docs.aws.amazon.com/ja_jp/kendra/latest/dg/kendra-dg.pdf -O Kendra.pdf
wget https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/route53-dg.pdf -O Route53.pdf
aws s3 cp . s3://itoi-test-search-kendra/awsdoc/ --recursive
cd .. && rm -rf awsdoc
```

アップされたドキュメントの確認
```
aws s3 ls s3://itoi-test-search-kendra/awsdoc/ --recursive
2024-08-08 06:05:06   35883687 awsdoc/DynamoDB.pdf
2024-08-08 06:05:06    8906810 awsdoc/Kendra.pdf
2024-08-08 06:05:06   21465801 awsdoc/Lambda.pdf
2024-08-08 06:05:06    9515351 awsdoc/Route53.pdf
2024-08-08 06:05:06    4656587 awsdoc/VPC.pdf
```

S3のバケットポリシーを変更して、kendraからのsyncを許可する。
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::548124684278:role/service-role/AmazonKendra-sample-s3-role-ed2fce2f-68be-4405-9610-331e6f366f5c"
            },
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::itoi-test-search-kendra",
                "arn:aws:s3:::itoi-test-search-kendra/*"
            ]
        }
    ]
}
```

そのあと、kendraの設定画面で、検索対象のS3を変更し、再度syncする。

### トラブルシューティング

これでも期待通りの検索結果が得られない場合は設定を確認する。

kendraの検索対象のS3を確認
```
aws kendra list-data-sources --index-id <index_id>
```

検索対象のS3の詳細情報を確認する。
```
aws kendra describe-data-source --index-id 886888c9-68bb-492d-8c38-232300ea2042 --id 6057b52b-15dc-41da-8327-bbad6afca451

下記を確認すると良い
Configuration > BucketName // バケット名があっているか
Configuration > InclusionPrefixes // 検索対象のプレフィックス
Status // ACTIVEかどうか
LanguageCode // 期待通りの言語化、日本語ならja設定
```

検索対象のS3にデータが入っているか
```
aws s3 ls s3://itoi-test-search-kendra/<プレフィックス>/ --recursive
```

同期のログを確認し、失敗していないか確認する。
```
aws kendra list-data-source-sync-jobs --index-id <index_id> --id <S3ID>
```

再同期してみる
```
aws kendra start-data-source-sync-job --index-id <index_id> --id <S3ID>
```

## 検索周り

マネジメントコンソールで検索するにはこの画面を開く  
https://us-east-2.console.aws.amazon.com/kendra/home?region=us-east-2#indexes/bd79eb37-55f9-443e-af0b-fb4f2c85fc51/search

下記で検索対象先のS3を確認することが可能「Data source bucket」  
https://us-east-2.console.aws.amazon.com/kendra/home?region=us-east-2#indexes/bd79eb37-55f9-443e-af0b-fb4f2c85fc51/datasources/details/f7516854-ebe4-4e9c-92ad-7d6b7a9b2486

CLIで検索する、デフォルトだとus設定なのでjaにする。
```
aws kendra query \
    --index-id 886888c9-68bb-492d-8c38-232300ea2042 \
    --query-text "IPアドレス" \
    --attribute-filter '{ 
        "AndAllFilters": [
            {
                "EqualsTo": {
                    "Key": "_language_code",
                    "Value": {
                        "StringValue": "ja"
                    }
                }
            }
        ]
    }'
```

## TODO

- ファセット検索がしたい
- データ保存先がS3で検証していたが何が適切か、ユースケースごとに調査する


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