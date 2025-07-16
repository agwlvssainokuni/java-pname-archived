# java-pname

Java Physical Name Generator - 論理名から物理名を生成するツール

## 概要

java-pnameは、論理名（日本語やその他の言語で記述された名前）から物理名（プログラムで使用される変数名、関数名、カラム名など）を生成するSpring Bootアプリケーションです。

## 機能

- 論理名から以下の形式の物理名を生成：
  - `UPPER_SNAKE_CASE`
  - `lower_snake_case`
  - `UpperCamelCase`
  - `lowerCamelCase`
  - `UPPER-KEBAB-CASE`
  - `lower-kebab-case`

- 複数のインターフェース：
  - Webインターフェース（React + Material-UI）
  - コマンドラインインターフェース
  - バッチ処理

## 必要環境

- Java 21
- Node.js（フロントエンド開発時）

## クイックスタート

### Webアプリケーション

```bash
# プロジェクトをクローン
git clone https://github.com/agwlvssainokuni/java-pname.git
cd java-pname

# Webアプリケーションを起動
./gradlew :pname-web:bootRun
```

ブラウザで `http://localhost:8080` にアクセスして使用できます。

### コマンドライン

```bash
# コマンドラインツールを実行
./gradlew :pname-cmd:bootRun --args="論理名"
```

## 開発

### ビルド

```bash
# 全体をビルド
./gradlew build

# テスト実行
./gradlew test

# クリーンビルド
./gradlew clean build
```

### フロントエンド開発

```bash
cd pname-web

# 依存関係をインストール
npm install

# フロントエンドをビルド
npm run build

# リント実行
npm run lint
```

## プロジェクト構成

- **pname-common**: 共通ライブラリ（コア処理）
- **pname-cmd**: コマンドラインアプリケーション
- **pname-web**: Webアプリケーション（Spring Boot + React）
- **pname-batch**: バッチ処理アプリケーション

## アーキテクチャ

### 主要コンポーネント

1. **Tokenizer**: 論理名をトークンに分割
2. **Dictionary**: 単語辞書の管理
3. **Processor**: 論理名から物理名への変換処理
4. **CaseForm**: 各種ケース形式への変換

### 辞書ファイル

- `dict.tsv`: 単語変換辞書（TSV形式）
- カスタム辞書のアップロード機能

## API

### REST API

```
GET /pname?ln=論理名&type=UPPER_SNAKE
GET /pname?ln=論理名&tsv=true（TSV形式で出力）
POST /pname?dicttext=辞書テキスト（辞書アップロード）
POST /pname?dictreload=true（辞書リロード）
```

## ライセンス

Apache License 2.0

## 作者

agwlvssainokuni
