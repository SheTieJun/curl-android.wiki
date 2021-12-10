# curl+openssl+git submodule+github Action交叉编译

## 相关知识点
- git submodule
- github Action
- makefile 

## 相关文档
openssl
- 编译文档：[https://github.com/openssl/openssl/blob/master/INSTALL.md](https://github.com/openssl/openssl/blob/master/INSTALL.md)
- Android：[https://github.com/openssl/openssl/blob/master/NOTES-ANDROID.md](https://github.com/openssl/openssl/blob/master/NOTES-ANDROID.md)

CUrl
- 编译文档 ： [https://curl.se/docs/install.html](https://curl.se/docs/install.html)

 
## 创建项目
### 1.  添加子项目
	1. 添加curl: `git submodule add https://github.com/curl/curl.git` 
	2. 添加openssl: `git submodule add https://github.com/openssl/openssl.git`

### 2. 编写执行脚本
[temp_clang.sh](https://github.com/SheTieJun/curl-android/blob/master/temp_clang.sh)
这里是自己对自己的通用脚本进行简单修改，支持clang


```
# clang 只支持 armeabi-v7a arm64-v8a x86 x86_64
//for arch in armeabi-v7a arm64-v8a 
for arch in armeabi-v7a arm64-v8a 
do
     chmod +x temp_clang.sh
    ./temp_clang.sh $arch 
done
```
因为openssl 的x86需要一些特殊的参数,导致我总是编译失败，所以我就没加进这个脚本了

当然也用官方的设置方式可以输出x86
- `opensslDir`是输出目录
- `openssl_lib`这是so的输出目录（$opensslDir/lib）
 
为什么要改，因为curl支持ssl时需要检测的openssl的`opensslDir`下lib和inlcude,但是openssl-3.0.0默认输出的是`lib32`或者`lib64`这种,看camke文档它好像是可以检测，但是这里make不行。 不修改的话会导致curl 无法找openssl。
```SHELL
PATH=$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/bin:$ANDROID_NDK_ROOT/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin:$PATH
./Configure android-x86 --release -latomic --libdir=$openssl_lib no-asm shared no-cast no-idea no-camellia no-comp -D__ANDROID_API__=21 --prefix=$opensslDir  --openssldir=$opensslDir

make clean 

make

make install
```

### 2. 添加github action 
 `.github/workflows` 添加`android.yml`
 
```shell
name: Android CI

on:
  push:
    branches: [ master ]

jobs:
  build:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest
    steps:
      # 克隆代码
      - uses: actions/checkout@v2
      # 获取 子模块
      - name: Checkout submodules
        shell: bash
        run: |
          git submodule init
          git submodule update
       # 添加ndk    
      - name: Setup Android NDK
        uses: nttld/setup-ndk@v1.0.6
        id: setup-ndk
        with:
          ndk-version: r21 
          add-to-path: false
      # 添加工具，为make做准备
      - name: add autoconf automake libtool
        run: brew install autoconf automake libtool    
      - name: ndk bulid    
        working-directory:   
        run: |
          chmod +x start_build.sh
          echo ${{ steps.setup-ndk.outputs.ndk-path }}
          export ANDROID_NDK_ROOT=${{ steps.setup-ndk.outputs.ndk-path }}
          ./start_build.sh
	  ## 收集产物	  
      - name: Upload a Build Artifact  
        uses: actions/upload-artifact@v2
        with:
          name: ndk-openssl-curl-lib
          path: |
            ./android-lib-curl/**/include/
            ./android-lib-curl/**/lib/
            ./android-lib-openssl/**/include/
            ./android-lib-openssl/**/lib/
```
### 3. 推送代码到github上触发构建

git基础操作，这里不做描述 

### 4. 总结
1. 添加子模块（curl+openssl）
2. 编辑构建脚本
3. 添加github Action脚本（拉取代码->配置环境->make）
4. 推送代码触发脚本
5. 构建产物上传

[demo项目](https://github.com/SheTieJun/curl-android/actions/runs/1557121460)

## 其他
1. 子模块是可以更新、删除的
2. 收集的产物存放在github 是有有效期的，过期失效
3. 真香系列：google有提供curl的原始库支持
![](../../../image/google第三方原生库依赖.png)
[google-demo-prefab-curl-ssl](https://github.com/android/ndk-samples/tree/main/prefab/curl-ssl)
4. 可以利用这种方式构建其他项目，比如[ijkplayer](https://github.com/SheTieJun/Worker/blob/ijkplayerWorker/.github/workflows/ijkWorker.yml)
	流程：通过git拉取ijkplayer的代码->配置环境->执行构建->保存构建产物

[Github-Action-ijkplayer构建](../../github/Github-Action-ijkplayer构建.md)
