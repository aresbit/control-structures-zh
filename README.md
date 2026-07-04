# 控制结构：从 goto 到代数效应 (中文翻译)

Xavier Leroy 教授在法兰西公学院 (Collège de France) 2023-2024 学年的课程「Structures de contrôle: de goto aux effets algébriques」的中文翻译与数学扩展版。

## 原课程

- 主讲：Xavier Leroy (Collège de France, 软件科学讲席教授, OCaml 语言创始人之一)
- 时间：2024年1月-3月
- 原课程链接：https://xavierleroy.org/CdF/2023-2024/index.html

## 内容

10 章，涵盖从 goto 语句到代数效应 (algebraic effects) 的完整理论弧线：

1. **导言与课程大纲** — 冯·诺依曼执行模型的形式化描述
2. **控制结构的诞生** — 从 goto 到结构化编程，Böhm-Jacopini 定理证明
3. **非局部控制** — 子程序、异常、协程的形式语义
4. **声明式编程** — 表达式语言、响应式编程、函数式编程、逻辑编程
5. **续延与控制算子** — Plotkin 模拟定理、CPS 变换、定界续延
6. **效应的实践** — 从异常到 OCaml 5 效应处理器
7. **效应的理论** — 单子 (monads)、自由单子、代数效应与 Lawvere 理论
8. **效应的静态类型** — 类型与效应系统、checked exceptions
9. **程序逻辑** — Hoare 逻辑的统一多出口推广、分离逻辑
10. **异步编程补充** — 六种异步范式（回调、CPS、生成器、Promise、async/await、代数效应）的形式等价性分析

## 特色

- 从原始讲义出发，补全了详细的数学推导与逻辑展开
- 所有数学公式使用 LaTeX (`$$...$$`)，在 GitHub Pages 上通过 MathJax 正确渲染
- 中英术语对照表
- 每章附有前后导航

## 本地验证

```bash
cd docs
pip install pdftotext  # 如需文本提取
python scripts/promote_inline_math.py --apply
python scripts/fix_math_pipes.py --apply
GEM_HOME=/tmp/ghp-gems gem install --no-document 'kramdown:2.4.0' kramdown-parser-gfm rexml
GEM_HOME=/tmp/ghp-gems ruby scripts/verify_math_kramdown.rb
```

## 许可证

原课程内容版权归 Xavier Leroy / Collège de France 所有。中文翻译与数学扩展以 CC BY-NC-SA 4.0 许可发布。
