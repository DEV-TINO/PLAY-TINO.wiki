# API Documentation

- Host
`http://54.180.102.87:8080/`

## Endpoints

### 1.Get User
**\- 유저 정보 조회**

- **Endpoint:** `/user/{userId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `userId`: UUID (unique)
  - `userName`: String
- **Response Example:**
```json
{
    "userId": "8c15b177-158c-44cb-962f-63480c77ebe3",
    "userName": "TINO"
}
```