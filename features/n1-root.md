Feature Name: 预定义宏、编译选项和核心概念  
Feature Index: root  
Feature Author: up-th-bilibili(1710318399@qq.com)  
Feature Statement: Pass  
Feature Standard: CEI 1:2026  
Feature Registered Date: 2026/12/30  
***
# 简介
本 Feature 旨在将此前未曾整理的宏、编译选项等内容整理成文，并作为提案提交于 CEI 1。同时确定 CEI 1:2026 (Cex26)标准所对应的 C 标准为 ISO/IEC 9899:2024。
# 列表
| 类型 | 名称 | 数值/效果 |
| --- | :---: | ---: |
| 标准指定的编译选项 | 代号`NO_BREAK_CHANGE` | 禁用破坏 ISO C 兼容性的破坏性变更 |
| [宏](https://cextension.miraheze.org/wiki/%E9%A2%84%E5%A4%84%E7%90%86%E5%99%A8) | `__STDCEX__` | `1` |
| [宏](https://cextension.miraheze.org/wiki/%E9%A2%84%E5%A4%84%E7%90%86%E5%99%A8) | `__STDCEX_VERSION__` | `202602L` |
| [宏](https://cextension.miraheze.org/wiki/%E9%A2%84%E5%A4%84%E7%90%86%E5%99%A8) | `__cextension` | `202602L` |
| [宏](https://cextension.miraheze.org/wiki/%E9%A2%84%E5%A4%84%E7%90%86%E5%99%A8) | `__STDC__` | `has_flag("NO_BREAK_CHANGE")`<sup title="has_flag仅为标准文本中的注记符">\[注\]</sup>?`1`:`0` |

其他未提及的宏和编译选项请参照 ISO/IEC 9899:2024 在`__STDC__`为`1`时的相关规定(即便`__STDC__`被定义为`0`)，已提及的内容请参照上文。
