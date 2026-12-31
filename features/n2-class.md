Feature Name: 类的语法、语义与设计  
Feature Index: class  
Feature Author: up-th-bilibili(1710318399@qq.com)  
Feature Statement: Draft  
Feature Standard: CEI 1:2026
***
# 简介
类是一种高级语言抽象，其是有用且常用的，有助于使程序员更关注语义而非语法。

本 Feature 为 CEI 1 (C-Extension) 中的类定义了语法、语义，并对类进行了设计，有助于程序员能够进行抽象，同时在运行时仍保证运行速度。

# 增加的关键字
以下会列出类所添加的关键字，并携带注释说明。
| 关键字 | 注释 |
| :---: | :--- |
| `class` | 在启用`NO_BREAK_CHANGE`时，此关键字为软关键字，并优先识别为普通的名称而非优先识别为类语法的开启，这是为了兼容性而做出的考虑；而在未启用时，其为硬关键字，不可作为名称使用。 |
| `_Private` | —— |
| `__slots__` | —— |
| `__super__` | —— |

# 类的语法
类的声明语法被定义为 *attrbute_list* **class** *class_name* `[` \< *generic_type* \> `]` `[` **(** `[` *base_list* `]` **)** `]` (粗体表示不可变成分，斜体表示可变成分，普通体的`[]`表示可选)，如为声明，使用时需带分号，实现的语法与此相同，但携带的并非分号，而是类体。
