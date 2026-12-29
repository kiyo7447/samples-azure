# Azure サービスのサンプル集

Azureの各サービスをC#から操作するサンプル集です。多くはWPFアプリかコンソールアプリです。

## 構成

| フォルダ | 内容 |
|---|---|
| `AzureStorageBlob` / `AzureStorageFile` / `AzureStorageQueue` / `AzureStorageTable` | Azure Storage |
| `AzureDocumentDB` | DocumentDB（現Cosmos DB） |
| `AzureRedisCache` | Azure Redis Cache |
| `ServiceBusQueueWpfApplication` / `ServiceBusTopicWpfApplication` / `ServiceBusBrokeredMessageWpfApplication` | Service Bus |
| `ConsoleApplicationAzureServiceBus*` | Service BusのキューとEvent Hubsの送受信 |
| `ConsoleApplicationCreateTokenCSRF` | トークンの生成 |
| `LineBot` | LINE Messaging APIを使ったボット |
| `AzureCommonLibrary` | 共通ライブラリ |

## 環境

- .NET Framework 4.5.2〜4.6.2

## 開き方

`AzureSample.sln` をVisual Studioで開きます。実行には、自分のAzureリソースの接続情報が必要です。
