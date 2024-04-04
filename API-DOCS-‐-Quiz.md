### 4. Get All Comment
**\- 댓글 전체 조회**

**\- type- 정렬기준 : "heart" 또는 "latest" **
- **Endpoint:** `/problem/comment/{type}/{userId}?page=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `commentId`: UUID (unique)
  - `userId`: UUID (unique)
  - `content`: String
  - `heartCount`: Integer
  - `uploadTime`: LocalDateTime
  - `checkMyHeart`: Boolean
- **Response Example:**
```json
[
    {
        "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "userId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "content": "ㅋㅋ",
        "heartCount": 1,
        "uploadTime": "2024-03-31T14:14:52.157417",
        "checkMyHeart": "true"
    },
    {
        "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "userId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "content": "ㅋㅋ",
        "heartCount": 12,
        "uploadTime": "2024-03-31T14:14:52.157417",
        "checkMyHeart": "false"
    }
]
```

### 5. Save Comment
**\- 댓글 저장**

- **Endpoint:** `/promblem/comment`
- **Method:** `POST`
- **Request:** 
  - `userId`: UUID (unique)
  - `content`: String
- **Request Example:**
```json
{
    "userId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "content": "ㅋㅋ"
}

```
- **Response:**
  - `success`: boolean
- **Response Example:**
```json
{
    "success" : true
}
```

### 6. Update Comment
**\- 댓글 수정**

- **Endpoint:** `/promblem/comment`
- **Method:** `PUT`
- **Request:** 
  - `commentId`: UUID (unique)
  - `userId`: UUID (unique)
  - `content`: String
- **Request Example:**
```json
{
    "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "userId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "content": "ㅋㅋ"
}
```
- **Response:**
  - `success`: boolean
- **Response Example:**
```json
{
    "success" : true
}
```

### 7. Delete Comment
**\- 댓글 삭제**

- **Endpoint:** `/promblem/comment`
- **Method:** `PUT`
- **Request:** 
  - `commentId`: UUID (unique)
  - `userId`: UUID (unique)
- **Request Example:**
```json
{
    "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "userId": "f84d08e0-96d2-4f32-9a51-04144248e202"
}
```
- **Response:**
  - `success`: boolean
- **Response Example:**
```json
{
    "success" : true
}
```

### 8. Save CommentHeart
**\- 댓글 좋아요 저장**

- **Endpoint:** `/promblem/commentheart`
- **Method:** `POST`
- **Request:** 
  - `userId`: UUID (unique)
  - `commentId`: UUID (unique)
- **Request Example:**
```json
{
    "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "userId": "f84d08e0-96d2-4f32-9a51-04144248e202"
}
```
- **Response:**
  - `success`: boolean
- **Response Example:**
```json
{
    "success" : true
}
```

### 9. Delete CommentHeart
**\- 댓글 삭제**

- **Endpoint:** `/promblem/commentheart`
- **Method:** `DELETE`
- **Request:** 
  - `commentId`: UUID (unique)
  - `userId`: UUID (unique)
- **Request Example:**
```json
{
    "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "userId": "f84d08e0-96d2-4f32-9a51-04144248e202"
}
```
- **Response:**
  - `success`: boolean
- **Response Example:**
```json
{
    "success" : true
}
```