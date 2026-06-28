<<<<<<< HEAD
## 简介
  工具并非原创，只是解决原项目的一些报错,可以使用该工具在Macos中对wx小程序进行反编译
  适用于微信版本>3.8.0</br></br>

## 使用
### 1.装依赖

```
npm install
```
### 2.找到微信小程序包

打开微信小程序，然后进入如下目录，找到最新改动的目录就是你刚刚打开的小程序appid了
```
cd /Users/mac/Library/Containers/com.tencent.xinWeChat/Data/Documents/app_data/radium/Applet/packages
ll -lt
```
### 3.解包主包
```
./bingo.sh <主包文件路径>
```
例:
```
./bingo.sh /Users/mac/Library/Containers/com.tencent.xinWeChat/Data/Documents/app_data/radium/Applet/packages/wx0a9fe60af014143/__APP__.wxapkg
```

### 4.解子包
```
./bingo.sh <子包路径> -s=<子包解包后生成的文件夹>
```
例(还未测试，后续测试修复):
```
./bingo.sh /Users/mac/Library/Containers/com.tencent.xinWeChat/Data/Documents/app_data/radium/Applet/packages/w/wx0a9fe60af014143/_pages_guide_.wxapkg -s=/Users/whoami/Desktop/WxAPP/30/_pages_guide_
```

=======
# wxappUnpacker
这是一个将小程序编译的工具项目。
>>>>>>> 8727db28918f7dd76411023a28921a2097562f47
