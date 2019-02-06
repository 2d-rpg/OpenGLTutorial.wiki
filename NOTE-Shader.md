# プログラマブルシェーダ(Programmable Shaders)

## プログラマブルシェーダとは

頂点処理と画素処理のハードウェアをプログラム可能にして、機能をプログラムにより実装できるようにすること

## 画像の生成の仕組み

- **ラスタ化処理(rasterise)** : 頂点の情報から画素の情報への変換処理

- **レンダリングパイプライン** : 図形描画のためのパイプライン処理
  1. 頂点の画面上での位置を決定する(頂点処理)
  2. 頂点の位置と図形の種類をもとに画素の情報を生成する(ラスタ化処理)
  3. 画素の色を決定して画像を生成する(画素処理)

- **シェーディング言語** : 頂点処理と画素処理のハードウェアのプログラミングに用いるプログラミング言語．OpenGLは**GLSL(OpenGL Shading Language)**．プログラマブルシェーダは、通常いくつかのシェーダを組み合わせて構成されている．頂点処理を担当するものを**バーテックスシェーダ**、画素処理を担当するものを**フラグメントシェーダ**という．なお、これは最も単純な構成であり、これらのほかにもいくつかの異なる機能を持つシェーダを組み合わせる場合がある．

## シェーダプログラミング

- ### 作成手順(GLSL)
  1. `glCreateProgram()`関数によってプログラムオブジェクトを作成
  2. `glCreateShader()`関数によってバーテックスシェーダとフラグメントシェーダのシェーダオブジェクトを作成
  3. `glShaderSource()`関数によって、作成したそれぞれのシェーダオブジェクトに対してソースプログラムを読み込む
  4. `glCompileShader()`関数によって読み込んだソースプログラムをコンパイル
  5. `glAttachShader()`関数によってプログラムオブジェクトにシェーダオブジェクトを組み込む
  6. `glLinkProgram()`関数によってプログラムオブジェクトをリンク

  以上の処理によりシェーダのプログラムオブジェクトが作成されるので、図形を描画する前に`glUseProgram()`関数を実行して、図形の描画にこのシェーダプログラムを使うようにする．

- ### シェーダのソースプログラム(*.vert, *.frag)

- **バーテックスシェーダのソースプログラム point.vert**  
描画する図形の頂点の位置をそのままレンダリングパイプラインの次のステージに送る場合．
```
#version 150 core
in vec4 position;
void main() {
  gl_Position = position;
}
```

バーテックスシェーダの`in`変数には、CPUから送られた図形データの一つの頂点のデータが格納される．この頂点のデータを**頂点属性(attribute)** といい、この`in`変数を特に**attribute変数**という．頂点属性はCPUから一旦GPUが管理する頂点バッファオブジェクトと呼ばれるメモリに格納される．その後CPUから描画命令(draw call)を送ると、GPUは頂点バッファオブジェクトから頂点ごとに頂点属性を取り出してattribute変数に格納し、バーテックスシェーダの処理を実行する．`gl_Position`はGLSLの組み込み変数で、この変数に代入した値がパイプラインの次のステージ(ここではラスタライザ)に送られる．バーテックスシェーダは必ずこの変数に値を代入しなければならない．

- **フラグメントシェーダのソースプログラム point.frag**  
画素に赤色を設定する場合．
```
#version 150 core
out vec4 fragment;
void main() {
  fragment = vec4(1.0, 0.0, 0.0, 1.0);
}
```

`out`変数に代入したデータは、レンダリングパイプラインの次のステージに送られる．フラグメントシェーダの`out`変数に代入した値は、フレームバッファのカラーバッファに格納される．`vec4()`は四つの数値を`vec4`型にキャストする．出力変数`fragment`には色を表すR,G,B,およびA(不透明度)の4要素のベクトルを代入する．もしフレームバッファに値を格納しない(画素を描かない)なら、フラグメントシェーダで`discard`命令を実行する．

- ### プログラムオブジェクトの作成

シェーダのソースプログラムをGPUで実行するには、それらをコンパイル・リンクして、シェーダのプログラムオブジェクトを作成する必要がある．まず、`glCreateProgram()`関数で空のプログラムオブジェクトを作成し、`program`という定数に設定する．
```C++:
const GLuint program(glCreateProgram()); // program = glCreateProgram(); と同じ
```
**`GLuint glCreateProgram(void)`** : プログラムオブジェクトを作成する．戻り値は作成されたプログラムオブジェクト名(番号)で、作成できれば0でない正の整数、作成できなければ0を返す．

- ### シェーダオブジェクトの作成

次に、シェーダのソースプログラムをコンパイルして、シェーダオブジェクトを作成する．
`glGetShaderiv()`関数を使ってコンパイル時のエラーをチェックし、エラーが発生していれば`glGetShaderInfoLog()`でログを取り出して、エラーメッセージを表示する関数を作成する．関数名は`printShaderInfoLog()`とする．この関数の戻り値は、エラーが発生しなければ`GL_TRUE`、発生すれば`GL_FALSE`．
```C++:
/*
 * @fn
 * シェーダオブジェクトのコンパイル結果を表示する
 * @param shader シェーダオブジェクト名
 * @param str コンパイルエラーが発生した場所を示す文字列
 * @return エラーならば0を返す
 */
GLboolean printShaderInfoLog(GLuint shader, const char *str) {
    // コンパイル結果を取得する
    GLint status;
    glGetShaderiv(shader, GL_COMPILE_STATUS, &status);
    if (status == GL_FALSE) std::cerr << "Compile Error in " << str << std::endl;

    // シェーダのコンパイル時のログの長さを取得する
    GLsizei bufSize;
    glGetShaderiv(shader, GL_INFO_LOG_LENGTH, &bufSize);

    if (bufSize > 1) {
        // シェーダのコンパイル時のログの内容を取得する
        std::vector<GLchar> infoLog(bufSize);
        GLsizei length;
        glGetShaderInfoLog(shader, bufSize, &length, &infoLog[0]);
        std::cerr << &infoLog[0] << std::endl;
    }

    return static_cast<GLboolean>(status);
}
```
**`void glGetShaderiv(GLuint shader, GLenum pname, GLint *params)`** : シェーダオブジェクトの情報を取り出す．