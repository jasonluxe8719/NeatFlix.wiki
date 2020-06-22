# **Backend Routes**

## **HTML**

* `GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`favorites`**
* `GET /api/favorites` - returns user's favorite videos (My List)

### **`videos`**
* `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
* `GET /api/videos/:id` - returns video index item
* `POST /api/videos/:video_id/favorites` - add a video to My List
* `DELETE /api/videos/:video_id/favorites` - delete a video from My List

### **`genres`**
* `GET /api/genres/:id` - returns all videos for the selected genre
