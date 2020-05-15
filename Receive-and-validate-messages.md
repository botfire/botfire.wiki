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
$audio = bot::messaeg()->audio($file_id);
```


Get Voice
```PHP
$voice = bot::messaeg()->voice($file_id);
```

Get Video Note
```PHP
$videoNote = bot::messaeg()->videoNote($file_id);
```


Get Video
```PHP
$video = bot::messaeg()->video($file_id);
```

Get Animation
```PHP
$anim = bot::messaeg()->animation($file_id);
```

Get Document
```PHP
$doc = bot::id($chat->id)->document($file_id)->send();
```
