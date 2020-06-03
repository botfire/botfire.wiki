Send photo group

```php
bot::this()
->mediaGroup()
->photo(file_id1)
->photo(file_id2)
->send()
```
<br>

Send photo group With caption

```php
bot::this()
->mediaGroup()
->photo(file_id1)->caption('caption 1')
->photo(file_id2)->caption('caption 2')
->send()
```