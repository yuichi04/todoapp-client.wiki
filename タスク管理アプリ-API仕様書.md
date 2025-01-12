# タスク管理アプリケーション API仕様書

## 1. 概要

### 1.1 基本情報
- ベースURL: `https://api.task-management.com/v1`
- リクエスト形式: JSON
- 認証方式: Bearer Token

### 1.2 共通レスポンスフォーマット

#### 成功時
```json
{
  "status": "success",
  "data": {
    // レスポンスデータ
  }
}
```

#### エラー時
```json
{
  "status": "error",
  "error": {
    "code": "ERROR_CODE",
    "message": "エラーメッセージ"
  }
}
```

### 1.3 共通ステータスコード

ステータスコード | 説明
--|--
200 | リクエスト成功
201 | リソース作成成功
400 | 不正なリクエスト
401 | 認証エラー
403 | 権限エラー
404 | リソースが見つからない
422 | バリデーションエラー
500 | サーバーエラー

### 1.4 エンドポイント一覧

#### 認証API
メソッド | エンドポイント | 説明 | 認証要否
--|--|--|--
POST | /auth/register | ユーザー登録 | 不要
POST | /auth/login | ログイン | 不要
POST | /auth/logout | ログアウト | 必要

#### ボードAPI
メソッド | エンドポイント | 説明 | 認証要否
--|--|--|--
GET | /boards | ボード一覧取得 | 必要
POST | /boards | ボード作成 | 必要
GET | /boards/{board_id} | ボード詳細取得 | 必要
PUT | /boards/{board_id} | ボード更新 | 必要
DELETE | /boards/{board_id} | ボード削除 | 必要

#### リストAPI
メソッド | エンドポイント | 説明 | 認証要否
--|--|--|--
GET | /boards/{board_id}/lists | リスト一覧取得 | 必要
POST | /boards/{board_id}/lists | リスト作成 | 必要
GET | /boards/{board_id}/lists/{list_id} | リスト詳細取得 | 必要
PUT | /boards/{board_id}/lists/{list_id} | リスト更新 | 必要
DELETE | /boards/{board_id}/lists/{list_id} | リスト削除 | 必要
PATCH | /boards/{board_id}/lists/reorder | リスト並び替え | 必要

#### タスクAPI
メソッド | エンドポイント | 説明 | 認証要否
--|--|--|--
GET | /boards/{board_id}/lists/{list_id}/tasks | タスク一覧取得 | 必要
POST | /boards/{board_id}/lists/{list_id}/tasks | タスク作成 | 必要
GET | /boards/{board_id}/lists/{list_id}/tasks/{task_id} | タスク詳細取得 | 必要
PUT | /boards/{board_id}/lists/{list_id}/tasks/{task_id} | タスク更新 | 必要
DELETE | /boards/{board_id}/lists/{list_id}/tasks/{task_id} | タスク削除 | 必要
PATCH | /boards/{board_id}/lists/{list_id}/tasks/{task_id}/move | タスク移動 | 必要

#### コメントAPI
メソッド | エンドポイント | 説明 | 認証要否
--|--|--|--
GET | /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments | コメント一覧取得 | 必要
POST | /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments | コメント作成 | 必要
PUT | /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments/{comment_id} | コメント更新 | 必要
DELETE | /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments/{comment_id} | コメント削除 | 必要

#### タグAPI
メソッド | エンドポイント | 説明 | 認証要否
--|--|--|--
GET | /boards/{board_id}/tags | タグ一覧取得 | 必要
POST | /boards/{board_id}/tags | タグ作成 | 必要
PUT | /boards/{board_id}/tags/{tag_id} | タグ更新 | 必要
DELETE | /boards/{board_id}/tags/{tag_id} | タグ削除 | 必要

## 2. 認証API

### 2.1 アカウント作成
```
POST /auth/register
```

#### リクエストボディ
```json
{
  "email": "string",
  "password": "string",
  "name": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "email": "string",
    "name": "string",
    "created_at": "datetime"
  }
}
```

### 2.2 ログイン
```
POST /auth/login
```

#### リクエストボディ
```json
{
  "email": "string",
  "password": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "token": "string",
    "user": {
      "id": "string",
      "email": "string",
      "name": "string"
    }
  }
}
```

### 2.3 ログアウト
```
POST /auth/logout
```

#### リクエストヘッダー
```
Authorization: Bearer {token}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "Successfully logged out"
  }
}
```

## 3. ボードAPI

### 3.1 ボード一覧取得
```
GET /boards
```

#### クエリパラメータ
- `page`: ページ番号（デフォルト: 1）
- `per_page`: 1ページあたりの件数（デフォルト: 10）

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "boards": [
      {
        "id": "string",
        "name": "string",
        "description": "string",
        "created_at": "datetime",
        "updated_at": "datetime"
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 5,
      "total_count": 48
    }
  }
}
```

### 3.2 ボード作成
```
POST /boards
```

#### リクエストボディ
```json
{
  "name": "string",
  "description": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "description": "string",
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

### 3.3 ボード詳細取得
```
GET /boards/{board_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "description": "string",
    "created_at": "datetime",
    "updated_at": "datetime",
    "lists": [
      {
        "id": "string",
        "name": "string",
        "position": 1
      }
    ]
  }
}
```

### 3.4 ボード更新
```
PUT /boards/{board_id}
```

#### リクエストボディ
```json
{
  "name": "string",
  "description": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "description": "string",
    "updated_at": "datetime"
  }
}
```

### 3.5 ボード削除
```
DELETE /boards/{board_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "Board successfully deleted"
  }
}
```

## 4. リストAPI

### 4.1 リスト一覧取得
```
GET /boards/{board_id}/lists
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "lists": [
      {
        "id": "string",
        "name": "string",
        "position": 1,
        "created_at": "datetime",
        "updated_at": "datetime"
      }
    ]
  }
}
```

### 4.2 リスト作成
```
POST /boards/{board_id}/lists
```

#### リクエストボディ
```json
{
  "name": "string",
  "position": "number"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "position": 1,
    "board_id": "string",
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

### 4.3 リスト詳細取得
```
GET /boards/{board_id}/lists/{list_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "position": 1,
    "board_id": "string",
    "created_at": "datetime",
    "updated_at": "datetime",
    "tasks": [
      {
        "id": "string",
        "title": "string",
        "position": 1
      }
    ]
  }
}
```

### 4.4 リスト更新
```
PUT /boards/{board_id}/lists/{list_id}
```

#### リクエストボディ
```json
{
  "name": "string",
  "position": "number"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "position": 1,
    "board_id": "string",
    "updated_at": "datetime"
  }
}
```

### 4.5 リスト削除
```
DELETE /boards/{board_id}/lists/{list_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "List successfully deleted"
  }
}
```

### 4.6 リスト並び替え
```
PATCH /boards/{board_id}/lists/reorder
```

#### リクエストボディ
```json
{
  "list_order": [
    {
      "id": "string",
      "position": "number"
    }
  ]
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "Lists successfully reordered"
  }
}
```

## 5. タスクAPI

### 5.1 タスク作成
```
POST /boards/{board_id}/lists/{list_id}/tasks
```

#### リクエストボディ
```json
{
  "title": "string",
  "description": "string",
  "due_date": "datetime",
  "assignee_id": "string",
  "tags": ["string"],
  "position": "number"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "title": "string",
    "description": "string",
    "due_date": "datetime",
    "assignee": {
      "id": "string",
      "name": "string"
    },
    "tags": [
      {
        "id": "string",
        "name": "string",
        "color": "string"
      }
    ],
    "position": 1,
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

### 5.2 タスク更新
```
PUT /boards/{board_id}/lists/{list_id}/tasks/{task_id}
```

#### リクエストボディ
```json
{
  "title": "string",
  "description": "string",
  "due_date": "datetime",
  "assignee_id": "string",
  "tags": ["string"]
}
```

### 5.3 タスク移動
```
PATCH /boards/{board_id}/lists/{list_id}/tasks/{task_id}/move
```

#### リクエストボディ
```json
{
  "destination_list_id": "string",
  "position": "number"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "list_id": "string",
    "position": "number",
    "updated_at": "datetime"
  }
}
```

### 5.4 タスク削除
```
DELETE /boards/{board_id}/lists/{list_id}/tasks/{task_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "Task successfully deleted"
  }
}
```

## 6. コメントAPI

### 6.1 コメント一覧取得
```
GET /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments
```

#### クエリパラメータ
- `page`: ページ番号（デフォルト: 1）
- `per_page`: 1ページあたりの件数（デフォルト: 20）

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "comments": [
      {
        "id": "string",
        "content": "string",
        "user": {
          "id": "string",
          "name": "string"
        },
        "created_at": "datetime",
        "updated_at": "datetime"
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 5,
      "total_count": 48
    }
  }
}
```

### 6.2 コメント作成
```
POST /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments
```

#### リクエストボディ
```json
{
  "content": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "content": "string",
    "user": {
      "id": "string",
      "name": "string"
    },
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

### 6.3 コメント更新
```
PUT /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments/{comment_id}
```

#### リクエストボディ
```json
{
  "content": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "content": "string",
    "user": {
      "id": "string",
      "name": "string"
    },
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

### 6.4 コメント削除
```
DELETE /boards/{board_id}/lists/{list_id}/tasks/{task_id}/comments/{comment_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "Comment successfully deleted"
  }
}
```

## 7. タグAPI

### 7.1 タグ一覧取得
```
GET /boards/{board_id}/tags
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "tags": [
      {
        "id": "string",
        "name": "string",
        "color": "string",
        "created_at": "datetime"
      }
    ]
  }
}
```

### 7.2 タグ作成
```
POST /boards/{board_id}/tags
```

#### リクエストボディ
```json
{
  "name": "string",
  "color": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "color": "string",
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

### 7.3 タグ更新
```
PUT /boards/{board_id}/tags/{tag_id}
```

#### リクエストボディ
```json
{
  "name": "string",
  "color": "string"
}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "id": "string",
    "name": "string",
    "color": "string",
    "updated_at": "datetime"
  }
}
```

### 7.4 タグ削除
```
DELETE /boards/{board_id}/tags/{tag_id}
```

#### レスポンス
```json
{
  "status": "success",
  "data": {
    "message": "Tag successfully deleted"
  }
}
```