Send group photos

```php
bot::this()
->mediaGroup()
->photo(file_id1)
->photo(file_id2)
// ...
->send()
```
<br>

Send group photos With caption

```php
bot::this()
->mediaGroup()
->photo(file_id1)->caption('caption 1')
->photo(file_id2)->caption('caption 2')
->send()
```
<br>

### mediaGroup methods

| message method  | 
| ------- |
| photo($file_id)  | 
| video($file_id)  |
| animation($file_id) |
| audio($file_id) |
| document($file_id) |

| option method  |
| ------- |
| caption($caption) |
| parse_mode("HTML") |
| width($int) |
| height($int) |
| duration($int) |
| supports_streaming($val) |
| performer($val) |
| title($val) |
| thumb($val) |
