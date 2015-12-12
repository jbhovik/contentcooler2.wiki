# Welcome to Content Cooler!

### Description:
Content Cooler is an media repository for storing and viewing/playing all your content. Watch movies, listen to music, view pictures, and enjoy other types of media all instantly available via the World Wide Web. You can upload content, and it will immediately be added the Content Library list. Click on a content item in the list, and you will be brought to a content player where you can view or listen to your content. Have a hankering for some content? Open the Content Cooler and enjoy! 

![](http://45.55.19.205:3000/ContentCoolerPics/Login.png)
Log in or register a new account

![](http://45.55.19.205:3000/ContentCoolerPics/LibraryAll.png)
Upload content by clicking 'Upload some content,' delete content by clicking on the red 'X' (available on mouse hover), and click on the silhouetted check-mark to add content to your Favorites list. Consume content by clicking on an item in the list. Click on 'My Favorites' and other playlist buttons to list content belonging to their respective lists.

![](http://45.55.19.205:3000/ContentCoolerPics/LibraryPictures.png)
Click on any of the content-filtering buttons to view their respective lists.

![](http://45.55.19.205:3000/ContentCoolerPics/LibraryFavorites.png)
Click on 'My Favorites' to view only your favorite content.

![](http://45.55.19.205:3000/ContentCoolerPics/ContentPlayerVideo.png)
Click on a video content type to view a movie in Content Player. Enjoy such modern controls as play, pause, volume, as well as full-screen mode.

![](http://45.55.19.205:3000/ContentCoolerPics/ContentPlayerAudio.png)
Click on an audio content type to listen to an audio file in the Content Player. Again, play and pause are readily available.

![](http://45.55.19.205:3000/ContentCoolerPics/ContentPlayerPicture.png)
Click on a picture content type to view pictures in the Content Player. Enjoy every pixel.

At any time, you can logout, go back to your content library, or play/view media in the Content Player.

### Database Schema:
The Content Cooler database consists primarily of two entities: items and users. Items represent content entities, while users represent those people who use Content Cooler.

The item schema consists of the following properties, with their respective meaning:<br>
user: The content type's user. The person who 'owns' the content.<br>
video: The server's local path the where the content is stored.<br>
title: The name of the content file that was uploaded.<br>
type: The type of the content file (i. e. 'video/mp4').<br>
isfavorite: A boolean that determines if the content file is a favorite or not.<br>
created: When the item was created.<br>

Here is the item Mongoose schema:<br>
`var itemSchema = new Schema({`<br>
    `user: {type: ObjectId, ref: 'users'},`<br>
    `video: String,`<br>
    `title: String,`<br>
    `type: String,`<br>
    `isfavorite: Boolean,`<br>
    `created: {type: Date, default: Date.now},`<br>
`});`

The user schema consists of the following properties, with their respective meaning:<br>
name: The person's full name.<br>
username: The person's login name for Content Cooler.<br>
currMovie: The server's local path to the user's currently selected content for Content Player.<br>
password_hash: The user's password hash.<br>

Here is the user Mongoose schema:<br>
`var userSchema = new Schema({`<br>
    `name: String,`<br>
    `username: {type: String, index: true, unique: true},`<br>
    `currMovie: String,`<br>
    `password_hash: String,`<br>
`});`

### Future Work:
The future of Content Cooler is bright. Here are some of the features we here at ContentMasters, inc. would like to implement.

1. We have a goal to support every content file type known to man. Any kind of content, well-known or not, should work perfectly in Content Cooler.

2. Implement a system-wide search to find content. Sometimes your media lists can grow quite large, which makes finding a particular piece of content difficult. This search would alleviate that pain.

3. Implement a visualization for audio content. While you're listening to your favorite audio, the least we could do is supply you with something to watch.

4. Responsive movie and image delivery. The Content Player doesn't responsively re-size to match the user's screen size. With responsive re-sizing, the content would be more readily consumable.

5. Enhance the look and feel of Content Cooler. Content Cooler is fabulous as it stands currently, but applications can always use a fresh coat of paint.

6. Utilize meta scrapers to download cover art and other information about content, for displaying to the user.