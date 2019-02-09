# Slack

[招待リンク](https://join.slack.com/t/rpgbyjavafx/shared_invite/enQtNTQ2NTYwODQ5OTA3LTNkYjg3YmEyZTJiMjE4NTU0MWY0OGFmMzJkNTdiY2EwN2FiNzNiYWU2OWNkNGE2ZDEyYWNmNDQ1Njk1NWNmYzI)

# 開発環境

- Language : C++ 17
- IDE : CLion 2018 or Visual Studio 2017
- Build : CMake 3.13 or MSVC 15
- OS : macOS Mojave & Windows 10
- Library : OpenGL, ~~GLUT,~~ GLFW, GLEW, OpenAL, SDL(検討中)

# 導入
## macOS Mojave 10.14.2 の場合
Terminalで  
```
brew install glm
``` 
```
brew install glfw
``` 
```
brew install glew
``` 
HomebrewからOpenGLとGLFWとGLEWをインストール後  
```
git clone https://github.com/2d-rpg/OpenGLTutorial.git
```  
でcloneし、CLionでimportする.  

**注) GLFWに関して、FindGLFW.cmakeがデフォルトで入っていない．そのため自分で用意する必要がある．**  
まず、`/Applications/CLion.app/Contents/bin/cmake/mac/share/cmake-3.13/Modules` に**FindGLFW.cmake**を作り、Atomなどのテキストエディタで開く.
```
/Applications/CLion.app/Contents/bin/cmake/mac/share/cmake-3.13/Modules$ touch FindGLFW.cmake
/Applications/CLion.app/Contents/bin/cmake/mac/share/cmake-3.13/Modules$ atom FindGLFW.cmake
```
中身は、以下のページを参照．一番おすすめなのは一番最初のページ．
- [CMake で GLFW を見つける](https://qiita.com/benikabocha/items/152bc3a34a0c1e270252)
- [FindGLFW.cmake · GitHub](https://gist.github.com/Caellian/9be4a8a617e59ec3eee93b37a9cf19c9)
- [OpenSubdiv/FindGLFW.cmake at master · PixarAnimationStudios ...](https://github.com/PixarAnimationStudios/OpenSubdiv/blob/master/cmake/FindGLFW.cmake)

CMakeLists.txtは以下

```txt:CMakeLists.txt
cmake_minimum_required(VERSION 3.13)
project(OpenGLTutorial)

set(CMAKE_CXX_STANDARD 17)

find_package(GLFW  REQUIRED)
find_package(GLEW  REQUIRED)
find_package(OpenGL  REQUIRED)

add_executable(OpenGLTutorial
        main.cpp
        Object.h
        Shape.h
        Window.h)
include_directories( ${GLFW_INCLUDE_DIRS} ${OPENGL_INCLUDE_DIRS}  ${GLEW_INCLUDE_DIRS} )

target_link_libraries(OpenGLTutorial ${GLFW_LIBRARIES} ${OPENGL_LIBRARIES} ${GLEW_LIBRARIES} )
```

### 参考ページ
[MacユーザーのためのOpenGL始めかた](https://qiita.com/totepo18/items/b2a6bdb8054f8c9a1cbe)


## Windows 10 の場合

現在CMake(on CLion)でのビルドでGLEWの導入方法がよくわかっていないので、Visual Studio 2017を用いたMSVCでのビルドを推奨する．

- ## **Visual Studio 2017**

[Visual Studio 2017でのGLFWとGLEWのセットアップ方法(英語だが動画なので非常にわかりやすい)](https://www.youtube.com/watch?v=gCkcP0GcCe0)

ただし、プロジェクトのプロパティで追加ライブラリをいじるとき、動画では直打ちだがファイル選択(GUI)で行ったほうが良い．

- ## **CLion(非推奨)**
**1. GLFWのインストール**

[GLFWのダウンロードページ](https://www.glfw.org/download.html)からWindows版をダウンロードし、  
そこの`include/GLFW`フォルダを`C:MinGW/include`にコピーし、  
`lib-mingw`の中にある`.a`ファイル(静的ライブラリ libglfw3.a libglfw3dll.a)を`C:MinGW/lib`にコピーし、  
`.dll`ファイル(glfw3.dll)を`C:MinGW/bin`にコピーする．  

FindGLFW.cmakeはmacOSの場合と同様に作る．追加場所は`C:/Program Files/JetBrains/CLion 2018.3.4/bin/cmake/win/share/cmake-3.13/Modules`だが、管理者権限が必要なのでコマンドプロンプトかPowerShellを管理者として実行し(以下はPowerShellの例)、
```
PS C:\Program Files\JetBrains\CLion 2018.3.4\bin\cmake\win\share\cmake-3.13\Modules> new-item FindGLFW.cmake -type file
```
その後、メモ帳などを管理者として実行し、上のファイルを編集すればよい． 
 
しかし、Microsoft Visual Studio C++の分岐でERRORが出るので、`if(WIN32)`の中身は以下に変更する（今回はMicrosoft Visual Studio C++を用いないのでその部分の分岐を消す）．
```
if (MINGW)
        if (CMAKE_CL_64)
            find_library (GLFW_LIBRARIES
                NAMES
                    glfw3
                PATHS
                    "${GLFW_ROOT}/lib"
                    "${GLFW_ROOT}/lib-mingw-w64"
                DOCS
                    "The GLFW library"
            )
        else ()
            find_library (GLFW_LIBRARIES
                NAMES
                    glfw3
                PATHS
                    "${GLFW_ROOT}/lib"
                    "${GLFW_ROOT}/lib-mingw"
                DOCS
                    "The GLFW library"
            )
        endif ()
     else()
        find_library (GLFW_LIBRARIES
            NAMES
                glfw3
            PATHS
                "${GLFW_ROOT}/lib"
            DOCS
                "The GLFW library"
        )
    endif()
```

**2. GLEWのインストール**

現在調査中……

おそらく、MinGW用がもともと用意されておらず、MVSC用しかないのでどうにかGLEWをMinGW用にビルドすれば導入できる．  
それっぽいのにたどり着いたのでリンクを貼る．

https://stackoverflow.com/questions/6005076/building-glew-on-windows-with-mingw

導入できなければ、GLFW&SDLでの開発を検討．

### 参考ページ
[GLFWを導入する](http://www.cho-design-lab.com/2015/04/21/intro_glfw/)
