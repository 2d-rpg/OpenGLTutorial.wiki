# GLFW 覚書き

## 参考ページ

以下から抜粋．こちらの方がより詳しく書いているので一読することをオススメする．
- [GLFWによるOpenGL入門 - GLFWdraft.pdf](http://marina.sys.wakayama-u.ac.jp/~tokoi/GLFWdraft.pdf)

## GLFWの主な関数

- **`int glfwInit(void)`** : GLFWを初期化する．<u>ほかの全てのGLFWの関数を実行する前に</u>実行する必要がある．初期化に成功すれば`GL_TRUE`(値は1)、失敗すれば`GL_FALSE`(値は0) を返す．

- **`GLFWwindow *glfwCreateWindow(int width, int height, const char *title, GLFWmonitor *monitor, GLFWwindow *share)`** : GLFWのウィンドウを作成する．戻り値は作成したウィンドウのハンドル．ウィンドウが開けなければ`NULL`を返す．
  - **monitor**  
ウィンドウをモニタ(ディスプレイ) の全面に表示するとき(フルスクリーンモード)、表示するモニタを指定する．フルスクリーンモードでなければNULLを指定する．
  - **share**  
引数`share`に他のウィンドウのハンドルを指定すれば、そのウィンドウとテクスチャなどのリソースを共有する．`NULL`を指定すれば、リソースの共有は行わない．

- **`void glfwMakeContextCurrent(GLFWwindow *const window)`** : 引数`window`に指定したハンドルのウィンドウのレンダリングコンテキストをカレント(処理対象)にする．レンダリングコンテキストは描画に用いられる情報で、ウィンドウごとに保持される．図形の描画はこれをカレントに設定したウィンドウに対して行われる．
  - **window**  
OpenGLの処理対象とするウィンドウのハンドル．

- **`void glClearColor(GLfloat R, GLfloat G, GLfloat B, GLfloat A)`** : 後に`glClear(GL_COLOR_BUFFER_BIT)`でウィンドウを塗り潰す色を指定する．
  - **A**  
アルファ値．OpenGLでは不透明度として扱われる(0で透明、1で不透明)．

- **`int glfwWindowShouldClose(GLFWwindow *const window)`** : `window`に指定したウィンドウを閉じる必要があるとき、戻り値は非ゼロになる．

- **`void glClear(GLbitfield mask)`** : ウィンドウを塗り潰す．`mask`には塗り潰すバッファを指定する．フレームバッファは色を格納するカラーバッファのほか、隠面消去処理に使うデプスバッファ、図形の型抜きを行うステンシルバッファなどの複数のバッファで構成されており、これらが一つのウィンドウに重なっている．`mask`に`GL_COLOR_BUFFER_BIT`を指定したときは、カラーバッファだけを`glClearColor()`関数で指定した色で塗り潰す．

- **`void glfwSwapBuffers(GLFWwindow *const window)`** : `window`に指定したウィンドウのカラーバッファを入れ替える．図形を描画した後にこの関数を実行しなければ、描画したものは画面に表示されない．

  - **ダブルバッファリング**  
図形はフレームバッファのカラーバッファに描画される．このカラーバッファの内容が読み出されて画面に表示される．ここでフレームバッファへの描画と読み出しを同時に行うと、表示にちらつきが発生してしまう．ダブルバッファリングはカラーバッファを二つ用意しておいて、一方を表示している間にもう一方に描画する手法．この描画が完了し、かつ直前の画面表示が完了した時点(垂直同期タイミング、V-Sync)でこの二つのカラーバッファを入れ替えることで、ちらつきの発生を抑える．

- **`void glfwWaitEvents(void)`** : マウスの操作などのイベントの発生を待つ．イベントが発生したら、それを記録してプログラムの実行を再開する．この関数はメインのループ以外で実行すべきではない．待ち時間の最大値を引数に秒で指定できる`glfwWaitEventsTimeout(double sec)`もある．ポーリング方式．

- **`void glfwPollEvents(void)`** : マウスの操作などのイベントを取り出し、それを記録する．この関数はプログラムを停止させないので、アニメーションのように連続して画面表示を更新する場合に使用する．ポーリング方式．

- **`void glfwTerminate(void)`** : GLFWの終了処理を行う．`glfwInit()`関数でGLFWの初期化に成功した場合は、プログラムを終了する前に、この関数を実行する必要がある．この関数はGLFWで作成した全てのウィンドウを閉じ、確保した全てのリソースを解放して、プログラムの状態を`glfwInit()`関数で初期化する前に戻す．この後にGLFWの機能を使用するには、再度`glfwInit()`関数を実行しなければならない．

- **`void   glfwWindowHint(int hint, int value)`** : この後に`glfwCreateWindow()`関数によって作成するウィンドウの特性を設定する([詳細](https://www.glfw.org/docs/latest/group__window.html#ga7d9c8c62384b1e2821c4dc48952d2033))．デフォルトの設定に戻すには`glfwDefaultWindowHints()`を呼び出す．

- **`void glfwSwapInterval(int interval)`** : ダブルバッファリングにおける、カラーバッファの入れ替えのタイミングを指定する．引数`interval`はカラーバッファを入れ替える際に待つディスプレイの垂直同期タイミング(V-Sync)の最小回数．通常は1．

## OpenGL 4.2 のデータ型
|OpenGLのデータ型|最小ビット数|C/C++のデータ型|説明|
|:-------------|:--------:|:------------|:--:|
|`GLboolean`|1||論理値|
|`GLbyte`|8||符号付き2進整数|
|`GLubyte`|8|`unsigned char`|符号なし2進整数|
|`GLchar`|8||文字列中の文字|
|`GLshort`|16||符号付き2進整数|
|`GLushort`|16||符号なし2進整数|
|`GLint`|32||符号付き2進整数|
|`GLuint`|32||符号なし2進整数|
|`GLint64`|64||符号付き2進整数|
|`GLuint64`|64||符号なし2進整数|
|`GLsizei`|32||非負の2進整数で表したサイズ|
|`GLenum`|32||2進整数で表した列挙子|
|`GLintptr`|※||符号付き2進整数|
|`GLsizeiptr`|※||非負の2進整数で表したサイズ|
|`GLsync`|※||同期オブジェクトのハンドル|
|`GLbitfield`|32||ビットフィールド|
|`GLhalf`|16||符号なしの値に符号化された半精度浮動小数点数|
|`GLfloat`|32|`float`|単精度浮動小数点数|
|`GLdouble`|64||倍精度浮動小数点数|

※ ポインタ（アドレス）を保持するのに必要なビット数