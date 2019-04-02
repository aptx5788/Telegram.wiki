Telegram 😂😂😂😂😂😂

# 1. Unable to resolve build file: XCBCore.BuildFile (namedReferencesCannotBeResolved) (in target 'Telegraph')
   ![](https://github.com/aptx5788/Telegram/blob/public/Screen%20Shot%202019-04-03%20at%2012.40.41%20AM.png)
   ![](https://github.com/aptx5788/Telegram/blob/public/Screen%20Shot%202019-04-03%20at%2012.40.49%20AM.png)
***

# 2. 
   ![](https://github.com/aptx5788/Telegram/blob/public/11.png)
![](https://github.com/aptx5788/Telegram/blob/public/22.png)
![](https://github.com/aptx5788/Telegram/blob/public/33.png)
![](https://github.com/aptx5788/Telegram/blob/public/44.png)

**`AoxCLdeMacBook-Pro:Telegram Aox.CL$ git submodule sync `**

**`Synchronizing submodule url for 'submodules/MtProtoKit'`**

**`Synchronizing submodule url for 'thirdparty/SSignalKit'`**


**`AoxCLdeMacBook-Pro:Telegram Aox.CL$ git submodule update --init --recursive`**

**`Cloning into '/Users/Aox/iOS Project/Telegram/submodules/MtProtoKit'...`**

**`Submodule path 'submodules/MtProtoKit': checked out '515bcf457ac7688b4baa377e5b906f538cd42817'`**

**`Submodule path 'thirdparty/SSignalKit': checked out 'f274dbca868638d585994025e11e460c3726bd21'`**

***

# 3. 
![](https://github.com/aptx5788/Telegram/blob/public/111.png)
![](https://github.com/aptx5788/Telegram/blob/public/222.png)

## 在 Finder 里找到，拖进去，全局把 #import “../../config.h” 改成 #import “config.h”

***

# 4.
![](https://github.com/aptx5788/Telegram/blob/public/0000.png)

申请 appid 和 hash 值

![](https://github.com/aptx5788/Telegram/blob/public/1111.png)

申请到的 appid 和 hash 值放到 configh.h 中

***

# 5.
![](https://github.com/aptx5788/Telegram/blob/public/8888.png)

出现这个问题 回退一下 回退完之后 重新设置一下 config.h 的路径

cd submodules/MtProtoKit

git checkout e4171b4