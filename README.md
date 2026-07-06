<img src="./Icons/Qt_for_Python_128px.png" alt="logo" height="120" align="right" />

# PyQt5 代码笔记

***用代码学 PyQt5 !***

![PyQt Version](https://img.shields.io/badge/PyQt-5.15-blue)
![license](https://img.shields.io/badge/license-GPL--3.0-brightgreen)
![Github stars](https://img.shields.io/github/stars/muziing/PyQt_practice.svg)
![GitHub forks](https://img.shields.io/github/forks/muziing/PyQt_practice.svg)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Imports: isort](https://img.shields.io/badge/%20imports-isort-%231674b1?style=flat&labelColor=ef8336)](https://pycqa.github.io/isort/)

## 重要说明！！

新版 **[「PySide6 代码教程」](https://github.com/muziing/PySide6-Code-Tutorial)** 初稿已经接近完成！**本项目的更新也渐趋结束**，新内容的补充完善会集中在新版教程。

新教程有如下升级：

- Python `3.10` + PySide `6.3`，版本新、功能更强大
- 项目组织结构更清晰
- 代码中注释讲解比例更高、更详细
- PySide 由 Qt 官方提供支持，比 PyQt 许可更宽松、文档更全面

欢迎新老读者[前往](https://github.com/muziing/PySide6-Code-Tutorial)阅读和提供贡献！

## 基本说明

- 每个模块（`.py`文件）都可运行，展示了各种控件的各种功能属性作用，代码中有注释讲解
- 在自己的机器上实际运行一下，仔细观察一下每个属性值的改变会怎样影响控件的外观行为，可能比静态的文档教程更有效。
- 目前还在更新完善中，也期待小伙伴加入，共同完善这个仓库（提交 PR 或者 [联系作者](https://muzing.top/about/) ）
- 由于作者精力有限，[Gitee仓库](https://gitee.com/muzing/PyQt_practice) 的更新维护可能不及时，最新修改以 [GitHub仓库](https://github.com/muziing/PyQt_practice) 为准

## 使用方法

1. Star 收藏本仓库，便于查找
2. 克隆本仓库到本地（ `git clone https://github.com/muziing/PyQt_practice.git` ），或[下载 zip](https://github.com/muziing/PyQt_practice/archive/refs/heads/master.zip) 归档并解压
3. 创建虚拟环境并激活
   - Windows: `python -m venv venv` `venv\Scripts\activate`
   - Linux/macOS: `python3 -m venv venv` `. venv/bin/activate`
4. 在命令行执行 `pip install -r requirements.txt` 安装依赖
5. 进入你感兴趣的控件对应的文件夹，运行任何一个`.py`文件观察效果
6. 对于大多数目录，首个文件都是一个 Markdown 文档，为 Qt 官方文档对应的中文翻译并简单整理版

以 [47-QListView](./47-QListView) 目录下的 [02-QListView-自动换行、布局间距、对齐、单词省略.py](./47-QListView/02-QListView-自动换行、布局间距、对齐、单词省略.py) 为例：

```python
# 02-QListView-自动换行、布局间距、对齐、单词省略.py
from PyQt5.Qt import *
import sys


class Window(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QListView-自动换行、布局间距、对齐、单词省略")
        self.resize(500, 500)
        self.data_list = [f"Item{i}" for i in range(15)]  # 将数据列表保存在属性中
        self.data_list.append("Something very very long")  # 再添加一个特殊的很长的项
        self.setup_ui()

    def setup_ui(self):
        btn = QPushButton("增大Spacing", self)
        btn.move(350, 200)
        list_view = QListView(self)  # 创建list view对象
        list_view.move(100, 100)
        list_view.resize(200, 200)
        slm = QStringListModel()  # 创建model模型
        slm.setStringList(self.data_list)  # 为模型设置数据
        list_view.setModel(slm)  # 为视图设置模型

        # -------自动换行---------
        list_view.setWrapping(True)  # 打开自动换行
        # 对于 Flow 为 TopToBottom，应该叫做“自动换列”，垂直空间不能一次全部显示所有项时，再右侧再加一列显示，而不是加滚动条

        # -------布局间距--------
        list_view.setSpacing(10)  # 默认为0

        def test_slot():
            """测试按钮的槽函数"""
            list_view.setSpacing(list_view.spacing() + 5)  # 修改此值会导致重新布局

        btn.clicked.connect(test_slot)

        # --------对齐-----------
        # setItemAlignment 只有在 ListMode 为 TopToBottom 且 wrapping 打开时才有效
        # list_view.setItemAlignment(Qt.AlignTop)  # 垂直靠上对齐
        list_view.setItemAlignment(Qt.AlignVCenter | Qt.AlignLeft)  # 垂直居中，水平靠左对齐

        # ------单词省略------
        list_view.setWordWrap(True)  # 启用单词省略，太长的文本将收到省略号...中
        # list_view.setTextElideMode(Qt.ElideLeft)  # 省略号在最左侧
        list_view.setTextElideMode(Qt.ElideMiddle)  # 省略号在中间
        # list_view.setTextElideMode(Qt.ElideNone)  # 无省略号，但是最后的内容仍然会被省略


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = Window()
    window.show()
    sys.exit(app.exec_())

```

1. 直接运行这段代码即可看到程序窗口和上面的 QListView 控件
2. 注释/取消注释第 26 行代码，以观察自动换行属性的效果
3. 按下"增大Spacing"按钮，以观察不同的 Spacing 值的显示效果
4. 每次注释掉40/41行代码中的一个，运行另一行，以观察不同的 ItemAlignment 值的对齐效果
5. 每次注释掉45/46/47行代码中的一个，运行剩下的那行，以观察不同的省略号模式的效果
6. 在同一目录（[47-QListView](./47-QListView)）下的第一个文件 [00-QListView-列表视图.md](./47-QListView/00-QListView-列表视图.md) 中查看更多信息

## PyQt 相关分享

[一些 PyQt 相关文档、教程、Demo、QSS 美化等收集整理](share.md)

[GitHub PyQt 相关仓库收集](https://github.com/stars/muziing/lists/pyqt)

## 打赏

如果本项目对你有帮助，希望可以请[我](https://muzing.top/about/)喝一杯冰可乐 :beer:。

![微信收款码](./Images/muzing-WeChat-Collection-QRCode.png)

## [仓库文件目录](toc.md)

**[点击图片以在线浏览带有超链接的思维导图](https://www.processon.com/view/link/60f23569637689739c3a5cbb)**

[![思维导图目录](./Images/TOC_mind_mapping.png)](https://www.processon.com/view/link/60f23569637689739c3a5cbb)

### 01 [PyQt基本结构](./01-PyQt基本结构)

0. [PyQt5-初体验.py](./01-PyQt基本结构/01-PyQt5-初体验.py)
1. [PyQt5程序基本结构分析.py](./01-PyQt基本结构/02-PyQt5程序基本结构分析.py)
2. [面向对象版本代码.py](./01-PyQt基本结构/03-面向对象版本代码.py)
3. [控件类的继承关系.py](./01-PyQt基本结构/04-控件类的继承关系.py)

### 02 [QObject](./02-QObject)

0. [QObject.py](./02-QObject/01-QObject.py)
1. [QObject_2.py](./02-QObject/02-QObject_2.py)
2. [信号的操作.py](./02-QObject/03-信号的操作.py)
3. [信号的操作（小案例1）.py](./02-QObject/04-信号的操作（小案例1）.py)
4. [信号的操作（小案例2）.py](./02-QObject/05-信号的操作（小案例2）.py)
5. [QObject类型判定.py](./02-QObject/06-QObject类型判定.py)
6. [QObject类型判定-案例.py](./02-QObject/07-QObject类型判定-案例.py)
7. [QObject对象删除.py](./02-QObject/08-QObject对象删除.py)
8. [PyQt事件机制.py](./02-QObject/09-PyQt事件机制.py)
9. [QObject定时器.py](./02-QObject/10-QObject定时器.py)
10. [QObject定时器-案例.py](./02-QObject/11-QObject定时器-案例.py)

### 03 [QWidget](./03-QWidget)

0. [QWidget-用户界面的基类.md](./03-QWidget/00-QWidget-用户界面的基类.md)
1. [QWidget-简介.py](./03-QWidget/01-QWidget-简介.py)
2. [QWidget-大小位置.py](./03-QWidget/02-QWidget-大小位置.py)
3. [QWidget-案例.py](./03-QWidget/03-QWidget-案例.py)
4. [QWidget-最大最小尺寸-API.py](./03-QWidget/04-QWidget-最大最小尺寸-API.py)
5. [QWidget-内容边距操作.py](./03-QWidget/05-QWidget-内容边距操作.py)
6. [QWidget-鼠标相关操作.py](./03-QWidget/06-QWidget-鼠标相关操作.py)
7. [QWidget-鼠标跟踪-API.py](./03-QWidget/07-QWidget-鼠标跟踪-API.py)
8. [QWidget-鼠标相关操作-案例.py](./03-QWidget/08-QWidget-鼠标相关操作-案例.py)
9. [QWidget-案例1-鼠标移入移出.py](./03-QWidget/09-QWidget-案例1-鼠标移入移出.py)
10. [QWidget-案例2-键盘点击案例.py](./03-QWidget/10-QWidget-案例2-键盘点击案例.py)
11. [QWidget-案例3-鼠标拖动窗口案例.py](./03-QWidget/11-QWidget-案例3-鼠标拖动窗口案例.py)
12. [QWidget-父子关系-API.py](./03-QWidget/12-QWidget-父子关系-API.py)
13. [QWidget-父子关系-案例.py](./03-QWidget/13-QWidget-父子关系-案例.py)
14. [QWidget-层级关系调整.py](./03-QWidget/14-QWidget-层级关系调整.py)
15. [QWidget-顶层窗口相关操作.py](./03-QWidget/15-QWidget-顶层窗口相关操作.py)
16. [QWidget-窗口状态.py](./03-QWidget/16-QWidget-窗口状态.py)
17. [QWidget-窗口最大化最小化、WindowFlags笔记.py](./03-QWidget/17-QWidget-窗口最大化最小化、WindowFlags笔记.py)
18. [QWidget-顶层窗口操作-案例.py](./03-QWidget/18-QWidget-顶层窗口操作-案例.py)
19. [QWidget-交互状态-显示隐藏控件、设置控件不可用.py](./03-QWidget/19-QWidget-交互状态-显示隐藏控件、设置控件不可用.py)
20. [QWidget-交互状态-是否被编辑、是否为活动窗口.py](./03-QWidget/20-QWidget-交互状态-是否被编辑、是否为活动窗口.py)
21. [QWidget-交互状态-关闭与释放.py](./03-QWidget/21-QWidget-交互状态-关闭与释放.py)
22. [QWidget-交互状态-案例-登录界面.py](./03-QWidget/22-QWidget-交互状态-案例-登录界面.py)
23. [QWidget-信息提示.py](./03-QWidget/23-QWidget-信息提示.py)
24. [QWidget-焦点控制.py](./03-QWidget/24-QWidget-焦点控制.py)

### 04 [QAbstractButton](./04-QAbstractButton)

0. [QAbstractButton-按钮的抽象基类.md](./04-QAbstractButton/00-QAbstractButton-按钮的抽象基类.md)
1. [QAbstractButton-简单介绍.py](./04-QAbstractButton/01-QAbstractButton-简单介绍.py)
2. [QAbstractButton-功能测试.py](./04-QAbstractButton/02-QAbstractButton-功能测试.py)
3. [QAbstractButton-状态设置.py](./04-QAbstractButton/03-QAbstractButton-状态设置.py)
4. [QAbstractButton-排他性.py](./04-QAbstractButton/04-QAbstractButton-排他性.py)
5. [QAbstractButton-模拟点击.py](./04-QAbstractButton/05-QAbstractButton-模拟点击.py)
6. [QAbstractButton-点击有效区域.py](./04-QAbstractButton/06-QAbstractButton-点击有效区域.py)
7. [QAbstractButton-可用信号.py](./04-QAbstractButton/07-QAbstractButton-可用信号.py)

### 05 [QPushButton](./05-QPushButton)

0. [QPushButton-普通按钮.md](./05-QPushButton/00-QPushButton-普通按钮.md)
1. [QPushButton-构造函数.py](./05-QPushButton/01-QPushButton-构造函数.py)
2. [QPushButton-菜单.py](./05-QPushButton/02-QPushButton-菜单.py)
3. [QPushButton-扁平化.py](./05-QPushButton/03-QPushButton-扁平化.py)
4. [QPushButton-默认处理.py](./05-QPushButton/04-QPushButton-默认处理.py)
5. [QPushButton-右键菜单.py](./05-QPushButton/05-QPushButton-右键菜单.py)
6. [QCommandLinkButton.py](./05-QPushButton/06-QCommandLinkButton.py)

### 06 [QToolButton](./06-QToolButton)

0. [QToolButton-工具栏按钮.md](./06-QToolButton/00-QToolButton-工具栏按钮.md)
1. [QToolButton-创建与基本显示.py](./06-QToolButton/01-QToolButton-创建与基本显示.py)
2. [QToolButton-样式设置.py](./06-QToolButton/02-QToolButton-样式设置.py)
3. [QToolButton-箭头.py](./06-QToolButton/03-QToolButton-箭头.py)
4. [QToolButton-自动提升.py](./06-QToolButton/04-QToolButton-自动提升.py)
5. [QToolButton-菜单和弹出模式.py](./06-QToolButton/05-QToolButton-菜单和弹出模式.py)
6. [QToolButton-可用信号.py](./06-QToolButton/06-QToolButton-可用信号.py)

### 07 [QRadioButton](./07-QRadioButton)

0. [QRadioButton-单选按钮.md](./07-QRadioButton/00-QRadioButton-单选按钮.md)
1. [QRadioButton-创建和基本设置、信号.py](./07-QRadioButton/01-QRadioButton-创建和基本设置、信号.py)
2. [QRadioButton-多组互斥问题.py](./07-QRadioButton/02-QRadioButton-多组互斥问题.py)

### 08 [QButtonGroup](./08-QButtonGroup)

0. [QButtonGroup-按钮组.md](./08-QButtonGroup/00-QButtonGroup-按钮组.md)
1. [QButtonGroup-创建与使用.py](./08-QButtonGroup/01-QButtonGroup-创建与使用.py)
2. [QButtonGroup-查看按钮、移除按钮、id操作、取消独占.py](./08-QButtonGroup/02-QButtonGroup-查看按钮、移除按钮、id操作、取消独占.py)
3. [QButtonGroup-信号.py](./08-QButtonGroup/03-QButtonGroup-信号.py)

### 09 [QCheckBox](./09-QCheckBox)

0. [QCheckButton-复选框.md](./09-QCheckBox/00-QCheckButton-复选框.md)
1. [QCheckBox-功能使用.py](./09-QCheckBox/01-QCheckBox-功能使用.py)
2. [QCheckBox-信号.py](./09-QCheckBox/02-QCheckBox-信号.py)



共54个目录，249个文件。

代码行数统计工具: github.com/AlDanial/cloc v1.92

| Language |    files |    blank |  comment |     code |
|:---------|---------:|---------:|---------:|---------:|
| Python   |      202 |     2328 |     1540 |     5301 |
| Markdown |       51 |     1410 |        0 |     2295 |
| -------- | -------- | -------- | -------- | -------- |
| SUM:     |      253 |     3738 |     1540 |     7596 |

