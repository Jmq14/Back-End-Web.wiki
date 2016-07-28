Welcome to the Back-End-Web wiki!

Models:
- User(online)
- Track(music)
- Play list(playlist)

APIs

## online
获取当前当前登录状态：
request.COOKIES.get('login') -> String 'True'/'False'

获取当前用户信息：
request.COOKIES.get('user') -> models.User user
在html里可以直接使用{% user.id %}之类的

----update---
coockie中还加入了user_name 和user_id

## music
model是Track
包含title,album,artist,lyrics...

## playlist
与user是many-to-many-field。
在user中，created_list对应playlist中的owner，是创建的歌单；marked_list对应playlist中的marked_by，是收藏的歌单