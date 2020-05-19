Get photo
```PHP
$photo = bot::message()->photo();
```
<br>

sample
```PHP
if( ! bot::message()->photo()){
  bot::this()->message('Not Valid : send photo')->send();
}
else{
  // get photo
  $photo = bot::message()->photo();
  $file_id = $photo[0]->file_id
}
```

<br>

Get Audio
```PHP
$audio = bot::messaeg()->audio();
```

Get Voice
```PHP
$voice = bot::messaeg()->voice();
```

Get Video Note
```PHP
$videoNote = bot::messaeg()->videoNote();
```

Get Video
```PHP
$video = bot::messaeg()->video();
```

Get Animation
```PHP
$anim = bot::messaeg()->animation();
```

Get Document
```PHP
$doc = bot::messaeg()->document();
```

Get Sticker
```PHP
$doc = bot::messaeg()->sticker();
```

Get Contact
```PHP
$contact = bot::messaeg()->contact();

// $contact->phone_number
```