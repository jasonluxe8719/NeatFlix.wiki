# **Backend Routes**

## **HTML**

* `GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**
* `GET /api/users` - returns user information (My List)
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`videos`**
* `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
* `GET /api/videos/:id` - returns video index item
* `POST /api/users/:id/my-list/:video_id` - add a video to My List
* `DELETE /api/users/:id/my-list/:video_id` - delete a video from My List

