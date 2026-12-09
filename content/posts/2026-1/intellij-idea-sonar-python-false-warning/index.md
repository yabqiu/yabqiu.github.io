---
title: "IntelliJ IDEA SonarQube 插件对 Python 代码的误报警告"
url: /intellij-idea-sonar-python-false-warning/
date: 2026-12-09T12:50:20-06:00
featured: false
draft: false
type: post
toc: false
# menu: main
usePageBundles: true
thumbnail: "../images/logos/python-logo.png"
categories:
  - Python
tags:
  - IntelliJ IDEA
  - SonarQube
comment: true
codeMaxLines: 80
showLastmod: true
lastmod:
---

很多编程语言都不让集合在遍历过程中删除元素，即使使用 Python 的 Comprehension 语法也是如此，所以通常的做法都会在一次循环当中获取待删除的元素列表，
然后再循环该列表从原集合中删除，也就是说需借助另一个集合来操作。

比如下面的 Python 代码

```python
>>> data={"1": 22, "2":22}
>>> for key in data:
...     data.pop(key)  # 用 del data[key] 是一样的效果
...
22
Traceback (most recent call last):
  File "<python-input-50>", line 1, in <module>
    for key in data:
               ^^^^
RuntimeError: dictionary changed size during iteration
>>> data
{'2': 22}
```

只删除了第一个元素,下一次迭代取值时检测到字典大小变化,抛出 RuntimeError。 <!--more-->

但换成下面的代码就行了

```python
>>> data={"1": 22, "2":22}
>>> for key in list(data):
...     data.pop(key)
...
22
22
>>> data
{}
```

因为上面 `for` 遍历的是一个新的集合 `list(data)`，可问题是如果把这段代码写到 IntelliJ IDEA (当前版本为 IntelliJ IDEA 2026.3.0.1, 
安装了 SonarQube 插件 13.3.0.95473) 中，看到的状况如下图所示

{{< bundle-image intellij-sonar-python-issue.png 610 >}}

Option + Enter, 按照 IntelliJ IDEA 的提示 "Remove this unnecessary `list()` call" 去掉 list 就变回了

```python
for key in data:
    data.pop(key)
```

就又成了问题代码，关键这是运行时异常。也就很可能在某天用 IntelliJ IDEA 查看代码时看到一个浅黄色背景的弱警告，听从它的重构建议就产生问题。

与我实际项目接近的一段代码是

```python
data = {"a": 1, "b": 2}
deleted = [
    (key, data.pop(key))
    for key in list(data)
    if key == "b"
]
print(deleted)
```

IntelliJ IDEA 也是建议把其中 `for key in list(data)` 改成 `for key in data`, 听它的话就不对了。

这里即使 pop 的是最后一个 key, 去掉 `list()` 后同样会抛出异常。

解决办法是换一种写法，让 IDEA 不再认为 `list()` 多余, 改成 `[*data]` 的方式就不会有警告了, 如

```python
for key in [*data]:
    ...

deleted = [
    (key, data.pop(key))
    for key in [*data]
    if key == "b"
]
```

或者从提示中的 "More actions..." 中把 SonarQube 的 `python:S7504` 规则禁用掉。
