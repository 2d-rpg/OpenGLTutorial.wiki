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
```GLSL:point.vert
#version 410 core
in vec4 position;
void main() {
  gl_Position = position;
}
```

バーテックスシェーダの`in`変数には、CPUから送られた図形データの一つの頂点のデータが格納される．この頂点のデータを**頂点属性(attribute)** といい、この`in`変数を特に**attribute変数**という．頂点属性はCPUから一旦GPUが管理する頂点バッファオブジェクトと呼ばれるメモリに格納される．その後CPUから描画命令(draw call)を送ると、GPUは頂点バッファオブジェクトから頂点ごとに頂点属性を取り出してattribute変数に格納し、バーテックスシェーダの処理を実行する．`gl_Position`はGLSLの組み込み変数で、この変数に代入した値がパイプラインの次のステージ(ここではラスタライザ)に送られる．バーテックスシェーダは必ずこの変数に値を代入しなければならない．

- **フラグメントシェーダのソースプログラム point.frag**  
画素に赤色を設定する場合．
```GLSL:point.frag
#version 410 core
out vec4 fragment;
void main() {
  fragment = vec4(1.0, 0.0, 0.0, 1.0);
}
```

`out`変数に代入したデータは、レンダリングパイプラインの次のステージに送られる．フラグメントシェーダの`out`変数に代入した値は、フレームバッファのカラーバッファに格納される．`vec4()`は四つの数値を`vec4`型にキャストする．出力変数`fragment`には色を表すR,G,B,およびA(不透明度)の4要素のベクトルを代入する．もしフレームバッファに値を格納しない(画素を描かない)なら、フラグメントシェーダで`discard`命令を実行する．

- ### 1. プログラムオブジェクトの作成

シェーダのソースプログラムをGPUで実行するには、それらをコンパイル・リンクして、シェーダのプログラムオブジェクトを作成する必要がある．まず、`glCreateProgram()`関数で空のプログラムオブジェクトを作成し、`program`という定数に設定する．
```C++:main.cpp
const GLuint program(glCreateProgram()); // program = glCreateProgram(); と同じ
```
**`GLuint glCreateProgram(void)`** : プログラムオブジェクトを作成する．戻り値は作成されたプログラムオブジェクト名(番号)で、作成できれば0でない正の整数、作成できなければ0を返す．

- ### 2. シェーダオブジェクトの作成

次に、シェーダのソースプログラムをコンパイルして、シェーダオブジェクトを作成する．

**`GLuint glCreateShader(GLenum shaderType)`** : シェーダオブジェクトを作成する．戻り値は作成されたシェーダオブジェクト名(番号)で、 作成できれば0でない正の整数、作成できなければ 0 を返す．引数`shaderType`は`GL_VERTEX_SHADER`または`GL_FRAGMENT_SHADER`．

```C++:main.cpp
// バーテックスシェーダのソースコードを文字列として読み込む
static const GLchar *vsrc[];

// シェーダオブジェクトを作成する(vobj)
const GLuint vobj(glCreateShader(GL_VERTEX_SHADER));

// シェーダのソースプログラムを読み込む
// sizeof vsrc / sizeof vsrc[0]は配列変数vsrcの要素数 (行数)
glShaderSource(vobj, sizeof vsrc / sizeof vsrc[0], vsrc, NULL);

// シェーダオブジェクトに読み込まれたソースファイルをコンパイルする
glCompileShader(vobj);
```

**`void glShaderSource(GLuint shader, GLsizei count, const GLchar **string, const GLint *length)`** : シェーダのソースプログラムを読み込む．  
- **shader**  
`glCreateShader()`関数の戻り値として得たシェーダオブジェクト名 (番号)．

- **count**  
引数`string`に指定した配列の要素数．

- **string**  
シェーダのソースプログラムの文字列の配列．行頭が`'#'`の行の行末には`'\n'`が必要．

- **length**  
`NULL`(`0`)でなければ、`length`の各要素には`string`の対応する要素の文字列の長さ(文字数)を格納する．また、この`length`の要素に負の値を格納したときは、`string`の対応する要素の文字列の終端がヌル文字 (`'¥0'`) になっている必要がある．

**`void glCompileShader(GLuint shader)`** ：シェーダオブジェクトに読み込まれたソースファイルをコンパイルする．引数`shader`はコンパイルするシェーダオブジェクト名(番号)．

シェーダのソースプログラムのコンパイルに成功すれば、それをプログラムオブジェクトに組み込む．組み込んだシェーダオブジェクトは不要な場合、ここで削除マークをつけておく．

```C++:main.cpp
glAttachShader(program, vobj);
glDeleteShader(vobj);
```

**`void glAttachShader(GLuint program, GLuint shader)`** : プログラムオブジェクト(引数`program`)にシェーダオブジェクト(引数`shader`)を組み込む．

**`void glDetachShader(GLuint program, GLuint shader)`** : プログラムオブジェクトからシェーダオブジェクトを取り外す．

**`void glDeleteShader(GLuint shader)`** : シェーダオブジェクトに削除マークを付ける．

`glDeleteShader()`関数で削除マークを付けたシェーダオブジェクトは、そのシェーダオブジェクトが全てのプログラムオブジェクトから `glDetachShader()`関数によって取り外されたときに削除される．またプログラムオブジェクトが削除されるときには、それに組み込まれているシェ ーダオブジェクトは自動的に取り外される．削除マークが付けられたシェーダオブジェクトは、それを組み込んだプログラムオブジェクトが全て削除された時点で削除される．なお、プログラムオブジェクト自体に削除マークを付けるには、`glDeleteProgram()`関数を用いる．削除マークを付けたプログラムオブジェクトは、どのレンダリングコンテキストでも使用 されなくなったときに削除される．

**`void glDeleteProgram(GLuint program)`** : プログラムオブジェクトに削除マークを付ける．  
  
- ### 3. プログラムオブジェクトのリンク

プログラムオブジェクトに必要なシェーダオブジェクトを組み込んだら、プログラムオブジェクトのリンクを行う．その前に、図形の頂点の位置を受け取るattribute変数(変数名`position`)の場所 (index) と、フラグメントシェーダから出力するデータを格納する変数(変数名`fragment`)の出力先 (colorNumber) を指定しておく．これらはいずれも 0 以上の整数．

CPU側のプログラムとGPU側のシェーダプログラムの間のデータの受け渡しは、このような番号を介して行う．これはGPUのハードウェアのレジスタ番号に相当する．

```C++:main.cpp
glBindAttribLocation(program, 0, "position");
glBindFragDataLocation(program, 0, "fragment");
glLinkProgram(program);
```

**`void glBindAttribLocation(GLuint program, GLuint index, const GLchar *name)`** : バーテックスシェーダの attribute 変数の場所 (番号) を指定する．attribute 変数はバーテックスシェーダのソースプログラム内では`in`変数として宣言される．

- **index**  
引数`name`に指定した attribute 変数の場所を示す0以上の整数．デフォルトは0．

- **name**  
バーテックスシェーダのソースプログラム中の attribute 変数の変数名の文字列．

**`void glBindFragDataLocation(GLuint program, GLuint colorNumber, const char *name)`** : フラグメントシェーダのソースプログラム中の`out`変数にカラーバッファを割り当てる．

- **index**  
引数`name`に指定した out 変数の場所 (番号) を、0以上の整数で指定する．デフォルトでは0が設定されている．0は標準のフレームバッファのカラーバッファを示す．

- **name**  
フラグメントシェーダのソースプログラム中の out 変数の変数名の文字列．

**`void glLinkProgram(GLuint program)`** : `program`に指定したプログラムオブジェクトをリンクする．これが成功すれば、シェーダプ ログラムが完成する．

- ### 4. シェーダプログラムの使用

図形の描画を行う前に、`glUseProgram()`関数で使用するプログラムオブジェクトを指定する．
```C++:main.cpp
glUseProgram(program);
```
**`void glUseProgram(GLuint program)`** : 図形の描画に使用するプログラムオブジェクトを指定する．引数`program`に0を指定すると、どのプログラムオブジェクトも使用されなくなる．

- ### <u>補足：`glUseProgram()`関数を実行する位置</u>

`glUseProgram(program);`は、使用するシェーダプログラムが１つしかなければ、`while`ループの前に置くことができるが、シェーダプログラムを描画命令のたびに切り替えて使う場合(通常はこちら)は、この`while`ループの中に置く．なお、シェーダプログラムが不要になれば`glUseProgram(0);`を実行するが、シェーダプログラムは使いっぱなしでも構わない．

- ### 5. エラーメッセージの表示

ここまではシェーダのコンパイルやリンクのときにエラーチェックを行っていなかった．GLSLといえどもプログラミング言語なので、書き間違えればエラーが発生する．その時、必ずエラーメッセージを表示するようにし、間違いを見つけやすくすることが重要である．

そこで `glGetShaderiv()`関数を使ってコンパイル時のエラーをチェックし、エラーが発生していれば`glGetShaderInfoLog()`でログを取り出して、エラーメッセージを表示する関数を作成する．関数名は`printShaderInfoLog()`とする．この関数の戻り値は、エラーが発生しなければ`GL_TRUE`、発生すれば`GL_FALSE`にする．

```C++:main.cpp
/*
 * @fn
 * シェーダオブジェクトのコンパイル結果を表示する
 * @param shader シェーダオブジェクト名
 * @param str コンパイルエラーが発生した場所を示す文字列
 * @return エラーが発生しなければGL_TRUE、発生すればGL_FALSE
 */
GLboolean printShaderInfoLog(GLuint shader, const char *str)
{
    // コンパイル結果を取得する
    GLint status;
    glGetShaderiv(shader, GL_COMPILE_STATUS, &status);
    if (status == GL_FALSE) std::cerr << "Compile Error in " << str << std::endl;

    // シェーダのコンパイル時のログの長さを取得する
    GLsizei bufSize;
    glGetShaderiv(shader, GL_INFO_LOG_LENGTH, &bufSize);

    if (bufSize > 1)
    {
        // シェーダのコンパイル時のログの内容を取得する
        std::vector<GLchar> infoLog(bufSize);
        GLsizei length;
        glGetShaderInfoLog(shader, bufSize, &length, &infoLog[0]);
        std::cerr << &infoLog[0] << std::endl;
    }

    return static_cast<GLboolean>(status);
}
```

**`void glGetShaderiv(GLuint shader, GLenum pname, GLint *params)`** : シェーダオブジェクトの情報を取り出す．

- **shader**  
情報を取り出すシェーダオブジェクト．

- **pname**  
シェーダオブジェクトから取り出す情報の種類．以下のものが指定できる．
  - `GL_SHADER_TYPE`  
  `shader`に指定したシェーダオブジェクトのシェーダの種類 (`GL_VERTEX_SHADER`, `GL_FRAGMENT_SHADER`) を調べて`*params`に格納する．
  - `GL_DELETE_STATUS`  
  `shader`に指定したシェーダオブジェクトに`glDeleteShader()`関数によって削除マークが付けられているかどうかを調べて、削除マークがついていれは`゙GL_TRUE`、ついていなけれは`゙GL_FALSE`を`*params`に格納する．
  - `GL_COMPILE_STATUS`  
  `shader`に指定したシェーダオブジェクトのコンパイルが成功したかどうかを調べて、成功していれは`゙GL_TRUE`、失敗していれは`゙GL_FALSE`を`*params`に格納する．
  - `GL_INFO_LOG_LENGTH`  
  `shader`に指定したシェーダオブジェクトのコンパイル時に生成されたログの長さを調べて`*params`に格納します。ログがなければ0を格納する．
  - `GL_SHADER_SOURCE_LENGTH`  
  `shader`に指定したシェーダオブジェクトのソースプログラムの長さを調べて`*params`に格納します。ソースプログラムがなければ0を格納する．

- **params**  
取り出した情報の格納先．

**`void glGetShaderInfoLog(GLuint shader, GLsizei maxLength, GLsizei *length, GLchar *infoLog)`** : シェーダオブジェクトのコンパイル時のログを取り出す．

  - **shader**  
  情報を取り出すシェーダオブジェクト．

  - **maxLength**  
  取り出すログの最大の長さ．引数`infoLog`に指定するログの格納先の大きさは、これより小さくなければならない．

  - **length**  
  取り出したログの実際の長さの格納先．

  - **infoLog**  
  取り出したログの格納先．

同様に、リンクの際には`glGetProgramiv()`を使ってエラーの発生をチェックし、エラーが発生していれば`glGetShaderInfoLog()`でログを取り出して、エラーメッセージを表示する．

なお、リンクが成功しても作成されたシェーダのプログラムオブジェクトが実行できない場合がある．これは描画を実行する前に`glValidateProgram()`を使って実行可能かどうかを調べて`glGetProgramiv()`で判定することができる．

```C++:main.cpp
/*
 * @fn
 * プログラムオブジェクトのリンク結果を表示する
 * @param program プログラムオブジェクト名
 * @return エラーが発生しなければGL_TRUE、発生すればGL_FALSE
 */
GLboolean printProgramInfoLog(GLuint program)
{
    // リンク結果を取得する
    GLint status;
    glGetProgramiv(program, GL_LINK_STATUS, &status);
    if (status == GL_FALSE) std::cerr << "Link Error." << std::endl;

    // シェーダのリンク時のログの長さを取得する
    GLsizei bufSize;
    glGetProgramiv(program, GL_INFO_LOG_LENGTH, &bufSize);

    if (bufSize > 1)
    {
        // シェーダのリンク時のログ内容を取得する
        std::vector<GLchar> infoLog(bufSize);
        GLsizei length;
        glGetProgramInfoLog(program, bufSize, &length, &infoLog[0]);
        std::cerr << &infoLog[0] << std::endl;
    }

    return static_cast<GLboolean>(status);
}
```

```C++:main.cpp
/*
 * @fn
 * プログラムオブジェクトの実行可能結果を表示する
 * @param program プログラムオブジェクト名
 * @return エラーが発生しなければGL_TRUE、発生すればGL_FALSE
 */
GLboolean printVlidateInfoLog(GLuint program)
{
    // 実行可能結果を取得する
    glValidateProgram(program);
    GLint status;
    glGetProgramiv(program, GL_VALIDATE_STATUS, &status);
    if (status == GL_FALSE) std::cerr << "Validate Error." << std::endl;

    // シェーダの描画実行時のログの長さを取得する
    GLsizei bufSize;
    glGetProgramiv(program, GL_INFO_LOG_LENGTH, &bufSize);

    if (bufSize > 1)
    {
        // シェーダのリンク時のログ内容を取得する
        std::vector<GLchar> infoLog(bufSize);
        GLsizei length;
        glGetProgramInfoLog(program, bufSize, &length, &infoLog[0]);
        std::cerr << &infoLog[0] << std::endl;
    }

    return static_cast<GLboolean>(status);
}
```

**`void glGetProgramiv(GLuint program, GLenum pname, GLint *params)`** : プログラムオブジェクトの情報を取り出す．

- **program**  
情報を取り出すプログラムオブジェクト．

- **pname**  
プログラムオブジェクトから取り出す情報の種類．以下のものが指定できる．これら以外にもある([詳細](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgram.xhtml))．

  - `GL_DELETE_STATUS`  
  `program`に指定したプログラムオブジェクトに`glDeleteProgram()`関数によって削除マークが付けられているかどうかを調べて、削除マークがついていれは`゙GL_TRUE`、ついていなけれは`゙GL_FALSE`を`*params`に格納する．
  - `GL_LINK_STATUS`  
  `program`に指定したプログラムオブジェクトのリンクが成功したかどうかを調べて、成功していれは`゙GL_TRUE`、失敗していれは`゙GL_FALSE`を`*params`に格納する．
  - `GL_VALIDATE_STATUS`  
  `program`に指定したプログラムオブジェクトの`glValidateProgram()`関数による検証結果を、`*params`に格納する、`*params`にはプログラムオブジェクトが現在のOpenGLの状態で実行可能なら`GL_TRUE`、実行できなけれは`゙GL_FALSE`が格納される．
  - `GL_INFO_LOG_LENGTH`  
  `program`に指定したプログラムオブジェクトのリンク時に生成されたログの長さを調べて`*params`に格納します。ログがなければ0を格納する．
  - `GL_ATTACHED_SHADERS`  
  `program`に指定したプログラムオブジェクトに組み込まれているシェーダオブジェクトの数を調べて`*params`に格納する．

- **params**  
取り出した情報の格納先．

**`void glValidateProgram(GLuint program)`** : プログラムオブジェクトが現在のOpenGLの状態で実行可能かどうかを検証する．引数`program`は検証するプログラムオブジェクト．結果は`glGetProgramiv()`関数の引数`pname`に`GL_VALIDATE_STATUS`を指定して取り出す．

**`void glGetProgramInfoLog(GLuint program, GLsizei maxLength, GLsizei *length, GLchar *infoLog)`** : シェーダオブジェクトのコンパイル時のログを取り出す．

  - **program**  
  ログを取り出すプログラムオブジェクト．

  - **maxLength**  
  取り出すログの最大の長さ．引数`infoLog`に指定するログの格納先の大きさは、これより小さくなければならない．

  - **length**  
  取り出したログの実際の長さの格納先．

  - **infoLog**  
  取り出したログの格納先．

シェーダのコンパイル直後のシェーダオブジェクトに対して`printShaderInfoLog()`を使ってエラーをチェックする．またリンク直後のプログラムオブジェトに対して`printProgramInfoLog()`を使ってエラーをチェックする．もしリンクに失敗していれば作成したプログラムオブジェクトを削除し、0を返す．

- ### 6. シェーダのソースプログラムを別のファイルから読み込む

シェーダのソースプログラムを別のファイルにして、C++のプログラムから実行時に読み込むようにする．こうすると、シェーダのソースプログラムに変更を加えたときにC++のプログラムをコンパイルし直さずに済む．

```C++:main.cpp
/*
 * @fn
 * シェーダのソースファイルを読み込んだメモリを返す
 * @param name シェーダのソースファイル名
 * @param buffer 読み込んだソースファイルのテキスト
 * @return 読み込み成功時のみtrueを返す
 */
bool readShaderSource(const char *name, std::vector<GLchar> &buffer)
{
    // ファイル名がNULLだった
    if (name == nullptr) return false;

    // ソースファイルを開く
    std::ifstream file(name, std::ios::binary);
    if (file.fail()) {
        // 開けなかった
        std::cerr << "Error: Can't open source file: " << name << std::endl;
        return false;
    }

    // ファイルの末尾に移動し現在位置(=ファイルサイズ)を得る
    file.seekg(0L, std::ios::end);
    auto length = static_cast<GLsizei>(file.tellg());

    // ファイルサイズのメモリを確保
    buffer.resize(length + 1);

    // ファイルを先頭から読み込む
    file.seekg(0L, std::ios::beg);
    file.read(buffer.data(), length);
    buffer[length] = '\0';

    if (file.fail()) {
        // うまく読み込めなかった
        std::cerr << "Error; Could not read source file: " << name << std::endl;
        file.close();
        return false;
    }

    // 読み込み成功
    file.close();
    return true;
}
```

さらに、この関数を使ってシェーダのソースファイルを読み込み、`createProgram()`関数を使ってプログラムオブジェクトを作成する関数`loadProgram()`を作成する．
```C++:main.cpp
/*
 * @fn
 * シェーダのソースファイルを読み込んでプログラムオブジェクトを作成する
 * @param vert バーテックスシェーダのソースファイル名
 * @param frag フラグメントシェーダのソースファイル名
 * @return エラーならば0を返す
 */
GLuint loadProgram(const char *vert, const char *frag)
{
    // シェーダのソースファイルを読み込む
    std::vector<GLchar> vsrc;
    const bool vstat(readShaderSource(vert, vsrc));
    std::vector<GLchar> fsrc;
    const bool fstat(readShaderSource(frag, fsrc));

    // プログラムオブジェクトを作成する
    return vstat && fstat ? createProgram(vsrc.data(), fsrc.data()) : 0;
}
```