Welcome to the Back-End-Web wiki!

Models:
- User(online)
- Music(music)
- Play list(playlist)

APIs

## online
获取当前当前登录状态：
request.COOKIES.get('login') -> String 'True'/'False'

获取当前用户信息：
request.COOKIES.get('user') -> models.User user
在html里可以直接使用{% user.id %}之类的

## music

## playlist