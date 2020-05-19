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
$audio = bot::message()->audio();
```

Get Voice
```PHP
$voice = bot::message()->voice();
```

Get Video Note
```PHP
$videoNote = bot::message()->videoNote();
```

Get Video
```PHP
$video = bot::message()->video();
```

Get Animation
```PHP
$anim = bot::message()->animation();
```

Get Document
```PHP
$doc = bot::message()->document();
```

Get Sticker
```PHP
$doc = bot::message()->sticker();
```

Get Contact
```PHP
$contact = bot::message()->contact();

// $contact->phone_number
```