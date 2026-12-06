> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_repack` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_repack/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_repack — Windows x64 バイナリ

[English](README.md) | 日本語

[pg_repack](https://github.com/reorg/pg_repack)の**非公式Windows x64バイナリ**です。テーブルやインデックスの再編成を行うツールです。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/pg_repack/releases/latest)から、利用中のPostgreSQLメジャーバージョンに一致するZIPを選んでください。[過去のReleases](https://github.com/pgextwin/pg_repack/releases)も確認できます。PostgreSQL **14〜18**向けの配布状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)に掲載しています。PostgreSQL 14のコミュニティサポートは2026年11月12日に終了します。

## インストール

1. バックアップを取得し、[上流ドキュメント](https://github.com/reorg/pg_repack)で必要条件を確認します。
2. ファイルを置き換える前にPostgreSQLを停止します。対応するZIPのlib/とshare/extension/以下のファイルを、PostgreSQLの同名ディレクトリに配置します。
3. ZIPには`bin/pg_repack.exe`も含まれます。対応するPostgreSQLの`bin/`へコピーしてください。EXEと拡張機能のDLLは同じPostgreSQLメジャーバージョン向けのものを使用します。事前ロードは不要です。実行権限やロックの扱いは上流の説明を確認してください。
4. 必要な設定を反映してPostgreSQLを起動し、利用するデータベースで`CREATE EXTENSION pg_repack;`を実行します。

ダウンロードしたファイルを、Releaseに掲載された`SHA256SUMS.txt`と照合してください。SPDX形式のSBOM、脆弱性レポート、署名付き証明の有無はReleaseで確認できます。本番環境に導入する前に、検証環境で動作を確認してください。

## ライセンス

機能、設定、制限事項は[上流のpg_repack](https://github.com/reorg/pg_repack)を参照してください。本配布は非公式のWindowsバイナリです。ライセンスは同梱の表示に従います。
