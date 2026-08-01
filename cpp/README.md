# FaceSlider-MultiLang C++(Qt) 组件

这是一个基于C++(Qt)的滑动变脸器组件，根据Web版本实现而成。

## 构建

此C++项目基于Qt6编写，使用cmake构建，要求cmake最低版本为3.16，因此要求使用者应具备Qt6及cmake环境。构建步骤如下：

```shell
git clone https://github.com/Str0keOOOO/FaceSlider-MultiLang
cd FaceSlider-MultiLang/cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build ./build --target all
```

如果成功执行了以上步骤的话，会在build目录下生成一个可执行文件以及两个qm翻译文件。

或者您也可以使用Qt Creator, Visual Studio构建此项目。

## 安装

使用者也可通过安装程序(installer.exe)直接安装可执行文件，此安装程序也位于此目录下（目前只有Windows版本的安装程序）。

## 效果展示

<img src="https://github.com/user-attachments/assets/d76a4020-cc39-4eba-9549-4e553c807bb9" title="interface display" style="zoom: 50%;" />

## 属性

| 属性名            | 类型      | 默认值        | 描述                               |
| ----------------- | --------- | ------------- | ---------------------------------- |
| `maxUnhappyCount` | `size_t`  | `3`           | 最大拒绝次数                       |
| `faceX`           | `double`  | `0.5`         | 对应于Web的`normal.face.px`        |
| `faceY`           | `double`  | `0.5`         | 对应于Web的`normal.face.py`        |
| `happiness`       | `double`  | `0.9`         | 对应于Web的`normal.face.happiness` |
| `drep`            | `double`  | `1.0`         | 对应于Web的`normal.face.drep`      |
| `title`           | `QString` | ——            | 对应于Web的`normal.ui.title`       |
| `subtitle`        | `QString` | ——            | 对应于Web的`normal.ui.subtitle`    |
| `btnHappyText`    | `QString` | `"cancel"`    | 取消按钮文字                       |
| `btnUnhappyText`  | `QString` | `"uninstall"` | 拒绝按钮文字                       |

所有setter方法均返回了类实例的引用，因此可链式调用所有setter方法。调用公有接口示例如下：

```C++
int main() {
    QApplication a;
    // ...
	FaceSlider w;
	w.setFaceX(0.5)
    	.setFaceY(0.5)
    	.setHappiness(0.2)
    	.setDrep(0.0)
    	.setTitle("Hey! Don't do that!")
    	.setSubtitle("Just cancel it, please.")
    	.setMaxUnhappyCount(20)
        .setBtnHappyText("Click me")
        .setBtnUnhappyText("Not this")
        .apply();// v1.1.0新增，必须在所有setter后调用以更新界面
    w.show();
    return a.exec();
}
```

> [!Warning]
>
> 注意，v1.1.0修改了内部的计算逻辑，移除了所有`setter`函数内部的属性计算，将计算逻辑全部移至新增的`apply()`函数中，以此保证正确的计算依赖关系并避免频繁的属性计算，因此在调用了所有`setter`函数后**必须调用`apply()`**来更新界面。

## 国际化

本C++版本还提供了**多语言**功能的支持，您可**右键界面**，选择相应的语言，目前仅支持简体中文、English。

<img src="https://github.com/user-attachments/assets/cbe65c33-7e6d-447d-92a6-e778033f1712" title="multi language" style="zoom:50%;" />
## 贡献

欢迎提交 Issue 或 Pull Request 来改进此组件。

本人主页[pigrich (pigrich)](https://github.com/pigrich)
