# 1. 概要
- **API名**: タスク管理API
- **ベースURL**: `https://api.example./com/v1`
- **認証方式**: Bearer Token(JWT)
- **データ形式**: JSON

# 2. エンドポイント一覧
HTTPメソッド | エンドポイント | 概要
-- | -- | --
POST | /auth/login | ユーザーのログイン
POST | /auth/logout | ユーザーのログアウト
POST | /auth/signup | ユーザーの登録
GET | /boards | ボードの一覧取得
POST | /boards | 新しいボードの作成
GET | /boards/{boardId} | 特定のボードの詳細取得
PATCH | /boards/{boardId} | ボード情報の更新
DELETE | /boards/{boardId} | ボードの削除
POST | /boards/{boardId}/lists | ボード内にリストを作成
POST | /tasks | 新しいタスクの作成
GET | /tasks/{taskId} | タスクの詳細取得
PATCH | /tasks/{taskId} | タスクの更新
DELETE | /tasks/{taskId} | タスクの削除
GET | /search | タスクの検索

# 3. 詳細仕様
## 3.1 認証
### 3.1.1 ログイン
- **エンドポイント**: `POST /auth/login`
- **概要**: ユーザーがログインしてトークンを取得する
- **リクエストボディ**:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```
- **レスポンス（成功時）**:
```json
{
  "message": "Login successful.",
  "user": {
    "id": "12345",
    "name": "John Doe",
    "email": "user@example.com"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
}
```
- **レスポンス（失敗時）**:
```json
{
  "message": "Invalid credentials.",
  "error_code": "AUTH001"
}
```
- **ステータス**:

|ステータスコード|説明|
|---------------|----|
|200|認証成功|
|401|認証失敗|
|500|サーバー内部で予期しないエラーが発生|
|502|サーバー間通信エラー|
|503|サーバーが一時的に利用不可|
|504|サーバー応答がタイムアウト|