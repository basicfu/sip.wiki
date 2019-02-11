> 针对创建bean后使用`对象名.属性名`赋值方式简化封装，在参数值很多的情况下简化了`对象名.属性名`为`属性名`的写法，本项目所有创建`bean`均使用此方式
### 封装后使用方式
```
val user = generate<User> {
    id = 1
    username = "sip"
    nickname = "sip"
    mobile = "18600000000"
    email = "basicfu@gmail.com"
}
```
### 普通`kotlin`使用方式
```
val user = UserDto()
user.id = 1
user.username = "sip"
user.nickname = "sip"
user.mobile = "18600000000"
user.email = "basicfu@gmail.com"
```
### 如果方法内上方有同名参数可以使用`this.`赋值
```
val id=1
val user = generate<UserDto> {
    this.id = 1
    username = "sip"
}
```