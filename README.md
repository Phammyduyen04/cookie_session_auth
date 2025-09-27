
# Cookie Session Authentication API

This is a Node.js application that handles user authentication with cookies and sessions. The following operations can be tested using Postman:

## Setup

### 1. **Install Dependencies**
Run the following command to install all required dependencies:
```bash
npm install
```

### 2. **Run the Application**
Start the application with:
```bash
node app.js
```
The app will be accessible at `http://localhost:3000`.

---

## Postman Test Cases

### 1. **Register (POST /register)**
To register a new user, send a `POST` request to `/register` with the following body:

**Request:**
- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/register`
- **Body (raw JSON)**:
  ```json
  {"username": "admin", "password": "12345"}
  ```

**Expected Response:**
- **Status Code**: 201 Created
- **Body**: Confirmation message indicating successful registration.

**Example Response**:
```json
{
  "message": "User registered successfully."
}
```
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
---

### 2. **Login (POST /login)**
To log in, send a `POST` request to `/login` with the following body:

**Request:**
- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/login`
- **Body (raw JSON)**:
  ```json
  {"username": "admin", "password": "12345"}
  ```

**Expected Response:**
- **Status Code**: 200 OK
- **Body**: Confirmation message with a session cookie.

**Example Response**:
```json
{
  "message": "Login successful."
}
```
![alt text](image-3.png)
![alt text](image-4.png)
**Note**: A session cookie will be set automatically after logging in. Ensure to include this cookie in subsequent requests to access protected routes.

---

### 3. **Go to Profile (GET /profile)**
To access the profile of the logged-in user, send a `GET` request to `/profile` with the session cookie.

**Request:**
- **Method**: `GET`
- **URL**: `http://localhost:3000/auth/profile`
- **Cookies**: Include the session cookie from the login response.

**Expected Response:**
- **Status Code**: 200 OK
- **Body**: The user's profile information.

```
![alt text](image-5.png)
---

### 4. **Logout (GET /logout)**
To log out, send a `GET` request to `/logout`. This will remove the session and the cookie.

**Request:**
- **Method**: `GET`
- **URL**: `http://localhost:3000/auth/logout`
- **Cookies**: Include the session cookie from the login response.

**Expected Response:**
- **Status Code**: 200 OK
- **Body**: Confirmation message indicating successful logout.

**Example Response**:
```json
{
  "message": "Logged out successfully."
}
```
![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)
After logging out, verify that the session has been deleted from the database and the cookie is no longer available.

---

## Conclusion

The `cookie_session_auth` project implements basic user authentication using sessions and cookies. Use the above Postman test cases to test registration, login, profile access, and logout functionality.

If you have any issues or questions, feel free to check the routes and models defined in the project.
