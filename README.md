# dotenv

<img src="https://yicode.tech/assets/logo.svg" width="60" height="60" alt="yicode logo">

MoonBit 的 `.env` 加载库。语义逐条对齐 **Bun v1.4.5**，不做「另一套 dotenv 方言」。

**完整文档：[yicode.tech](https://yicode.tech/#/product?code=bm2)**

## 为什么需要它

dotenv 生态里有好几种互不相同的实现：dotenv 本体、dotenv-expand、Bun、Node，各自对变量展开、引号、注释的处理都有细微差别。混用会在开发与生产之间产生静默的取值差异——同一个 `.env` 文件，本地读出来是 A，线上读出来是 B。

这个库只做一件事：**按 Bun 的规则，把一组 `.env` 文件读成一个 Map**。规则表来自实测而非文档推测，`AGENTS.md` 里的每条规则都对应一条测试用例。

## 功能特性

| 特性 | 说明 |
| --- | --- |
| 对齐 Bun | 文件发现顺序、语法、变量展开、作用域，逐条按 Bun 1.4.5 实测行为 |
| 纯函数 | 只返回 Map，不写进程环境，调用方决定怎么用 |
| 三级容错 | 缺文件跳过、坏行跳过、可选严格模式报出文件与行号 |
| 前向引用 | 同一文件内可以引用后面才定义的键 |
| 不跨文件展开 | `.env.local` 引用 `.env` 的键得到空串，与 Bun 一致 |
| 零依赖 | 不引入任何第三方包 |

## 安装

```bash
moon add chensuiyi/dotenv
```

## 快速上手

```moonbit
fn main {
  // dir：`.env` 文件所在目录；mode："development" / "production" / "test"
  // lookup：进程环境查询，由调用方提供；测试时可注入
  let vars = @dotenv.load("/srv/api", "production", fn(n) { @env.get_env_var(n) })
  let port = match vars.get("PORT") {
    Some(v) => v
    None => "3000"
  }
  println(port)
}
```

三个入口按严格程度递进：

| 函数 | 用途 |
| --- | --- |
| `load(dir, mode, lookup)` | 按 Bun 语义加载并合并；缺文件跳过、坏行跳过 |
| `load_strict(dir, mode, lookup)` | 同上，但坏行报错并指出文件与行号（配置校验用） |
| `files(dir, mode)` | 只给出「会读哪些文件」，按读取顺序 |

## 文件发现顺序

按优先级递增的顺序读取，后读的覆盖先读的：

1. `.env`
2. `.env.<mode>`
3. `.env.local`（`mode = "test"` 时跳过，与 Bun 一致）
4. `.env.<mode>.local`

文件不存在视为正常；存在但读不了是硬错误。

## 明确不做

- 不写进程环境（纯函数，只返回 Map）
- 不做 `NODE_ENV` 一致性校验——那是上层工具的职责
- 不支持 `\\` 转义：Bun 对 `\\${A}` 的结果无法自洽，请勿在值里使用
- 不提供 dotenv 风格的 `config()`（自动写入 `process.env`）

## 完整文档

语法细节、变量展开规则、作用域边界、与 dotenv / Node 的差异，都在官网：

**https://yicode.tech/#/product?code=bm2**

仓库里的 [README.full.md](README.full.md) 是这份文档的存档。

## 联系方式

- 仓库：https://github.com/chenbimo/dotenv
- 官网：https://yicode.tech
- 邮箱：yicode@qq.com
