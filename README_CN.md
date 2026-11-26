<p align="right"><a href="README.md">English</a> | <strong>简体中文</strong></p>

# CTF-RSA-Script
常见CTF出题脚本与解题脚本， 方便简单题型直接套脚本 hhh~

## 环境准备

Python 3.10+，依赖：`gmpy2`、`libnum`、`pycryptodome`。建议在虚拟环境中安装：

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

脚本按攻击类型命名；带 `_answer` 后缀的是参考解答。仓库中的 PEM 文件仅用于本地 CTF 示例，禁止复用于真实系统。
