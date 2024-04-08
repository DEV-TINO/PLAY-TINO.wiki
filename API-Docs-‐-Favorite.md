# API Documentation

- Host
`http://43.201.78.161:8080/`

## Endpoints

### 1.Get All Favorite 
**\- 게임 시작시 사진 16개 전송**

**\- gameId 생략 가능 -> 새로고침시 예외처리**
- **Endpoint:** `/favorite/start/user/{userId}?gameId=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `gameId`: UUID (unique)
  - `favoriteId`: UUID (unique)
  - `favoriteImage`: String (url)
  - `favoriteTitle`: String
- **Response Example:**
```json
[
   {
      "gameId": "f84d08e0-96d2-4f32-9a51-04144248e202",
      "favoriteList":  [
          {
              "favoriteId": "f84d08e0-96d2-4f32-9a51-04144248e202",
              "favoriteImage": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png",
              "favoriteTitle": "메롱 고양이"
          },
          {
              "favoriteId": "f84d08e0-96d2-4f32-9a51-04144248e202",
              "favoriteImage": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png",
              "favoriteTitle": "성준 고양이"
          }
     ]
  }
]
```
### 2. Save Rank
**\- 게임 결과 저장**

- **Endpoint:** `/favorite/rank`
- **Method:** `POST`
- **Request:** 
  - `gameId`: UUID (unique)
  - `favoriteId`: UUID (unique)
- **Request Example:**
```json
{
    "gameId": "f84d08e0-96d2-4f32-9a51-04144248e202",
    "favoriteId": "f84d08e0-96d2-4f32-9a51-04144248e202"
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
### 3. Get All Rank
**\- 랭킹 전체 조회**

- **Endpoint:** `/favorite/rank/all?page=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `favoriteId`: UUID (unique)
  - `favoriteImage`: String (url)
  - `favoriteTitle`: String
  - `favoriteRankCount`: Integer
  - `favoriteRankPercentage`: Double
- **Response Example:**
```json
[  
        {
            "favoriteId": "f84d08e0-96d2-4f32-9a51-04144248e202"
            "favoriteImage": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png",
            "favoriteTitle": "메롱 고양이",
            "favoriteRankCount": 10,
            "favoriteRankPercentage": 12.5
        },
        {
            "favoriteId": "f84d08e0-96d2-4f32-9a51-04144248e202"
            "favoriteImage": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png",
            "favoriteTitle": "메롱 고양이",
            "favoriteRankCount": 10,
            "favoriteRankPercentage": 12.5
        }
]
```

### 4. Get All Comment
**\- 댓글 전체 조회**

**\-** **type-** **정렬기준** **:** **"heartCount"** **또는** **"uploadTime"**
- **Endpoint:** `/favorite/comment/all/user/{userId}/{type}?page=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `commentId`: UUID (unique)
  - `userId`: UUID (unique)
  - `content`: String
  - `heartCount`: Integer
  - `uploadTime`: LocalDateTime
  - `userHeartExists`: Boolean
- **Response Example:**
```json
[
    {
        "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "userId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "content": "ㅋㅋ",
        "heartCount": 12,
        "uploadTime": "2024-03-31T14:14:52.157417",
        "userHeartExists": "true"
    },
    {
        "commentId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "userId": "f84d08e0-96d2-4f32-9a51-04144248e202",
        "content": "ㅋㅋ",
        "heartCount": 12,
        "uploadTime": "2024-03-31T14:14:52.157417",
        "userHeartExists": "true"
    }
]
```

### 5. Save Comment
**\- 댓글 저장**

- **Endpoint:** `/favorite/comment`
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

- **Endpoint:** `/favorite/comment`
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

- **Endpoint:** `/favorite/comment`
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

- **Endpoint:** `/favorite/comment-heart`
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

- **Endpoint:** `/favorite/comment-heart`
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