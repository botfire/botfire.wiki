 - Receive :
   - [Text](#Receiving-a-Text-Message-from-User)
   - [Photo](#receiving-an-image-from-user)
   - [Video](#receiving-a-video-file-from-user)
   - [Audio](#receiving-an-audio-file-from-user)
   - [Document](#Receiving-a-Document-from-User)
   - [Sticker](#Receiving-a-Sticker-from-User)



The following are the methods that can be used to receive various types of files and text from the user's client:

```php
// for getting message text sent by user
$text = bot::message()->text();

// for getting the video sent by the user
$video = bot::message()->video();
```

Note that if no video is sent by the user, the `$video` variable will have a value of `false`. Similarly, other methods follow the same pattern.

Here are some examples of how these methods can be used in different scenarios:

<br>

### Receiving a Text Message from User

In order to receive a text message from the user, we can simply call the `text()` method as shown below:

```php
$text = bot::message()->text();

if ($text) {
    echo "You sent me this text: " . $text;
} else {
    bot::this()->message("Sorry, I did not receive any text.")->send();
}
```

If the user sends a text message, the above code will output the text message. If the user does not send any message, the code will display a message saying that no text was received.


<br>

### Receiving an Image from User

In order to receive an image from the user, we can call the `photo()` method as shown below:

```php
$image = bot::message()->photo();

if ($image) {
    // Do something with the image file
} else {
    bot::this()->message("Sorry, I did not receive any image.")->send();
}
```

If the user sends an image, the above code will perform some operation on the image file. If the user does not send any image, the code will display a message saying that no image was received.

<br>


### Receiving an Audio File from User

To receive an audio file from the user, we can call the `audio()` method as shown below:

```php
$audio = bot::message()->audio();

if ($audio) {
    // Do something with the audio file
} else {
    bot::this()->message("Sorry, I did not receive any audio file.")->send();
}
```

If the user sends an audio file, the above code will perform some operation on the audio file. If the user does not send any audio file, the code will display a message saying that no audio was received.

<br>

### Receiving a Video File from User

To receive a video file from the user, we can call the `video()` method as shown below:

```php
$video = bot::message()->video();

if ($video) {
    // Do something with the video file
} else {
    bot::this()->message("Sorry, I did not receive any video file.")->send();
}
```

If the user sends a video file, the above code will perform some operation on the video file. If the user does not send any video file, the code will display a message saying that no video was received.

If the user sends a video file, the $video variable will be an object with the properties listed below:


- `duration`: The duration of the video in seconds.
- `width`: The width of the video.
- `height`: The height of the video.
- `mime_type`: The MIME type of the video file.
- `file_id`: The ID of the video file on Telegram servers.
- `file_unique_id`: The unique ID of the video file on Telegram servers.
- `file_size`: The size of the video file.
- `thumbnail`: A secondary object with information about the video thumbnail, including the file ID, unique file ID, dimensions, and file size.
- `thumb`: Same as `thumbnail`.

To access any of these values, the client can use getter methods. For example, to access the duration of the video, the client can use $video->duration.



<br>


### Receiving a Document from User

To receive a document from the user, we can call the `document()` method as shown below:

```php
$document = bot::message()->document();

if ($document) {
    // Do something with the document file
} else {
    bot::this()->message("Sorry, I did not receive any document.")->send();
}
```

If the user sends a document, the above code will perform some operation on the document file. If the user does not send any document, the code will display a message saying that no document was received.

<br>

### Receiving a Sticker from User

To receive a sticker from the user, we can call the `sticker()` method as shown below:

```php
$sticker = bot::message()->sticker();

if ($sticker) {
    // Do something with the sticker file
} else {
    bot::this()->message("Sorry, I did not receive any sticker.")->send();
}
```

If the user sends a sticker, the above code will perform some operation on the sticker file. If the user does not send any sticker, the code will display a message saying that no sticker was received.

By using these methods, we can easily receive different types of files and text from the user in our Telegram bot application.