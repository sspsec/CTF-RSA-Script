<p align="right"><strong>English</strong> | <a href="README_CN.md">简体中文</a></p>

# CTF-RSA-Script

A collection of Python challenge-generation and solver scripts for common CTF RSA attacks.

## Setup

Requires Python 3.10+ with `gmpy2`, `libnum`, and `pycryptodome`. Using a virtual environment is recommended:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Included Attack Categories

Scripts are named by attack/topic; files ending in `_answer.py` contain the corresponding reference solutions:

- **Basic RSA & Key Parsing**: PEM public/private key generation & reading (`公钥私钥生成.py`, `公钥私钥读取.py`, `私钥生成.py`, `私钥读取.py`, `simpleRSA.py`, `simpleRSA2.py`)
- **Low Public Exponent (`e`) & Broadcast Attack**: `低加密指数攻击.py`, `低加密指数广播攻击.py`
- **Wiener's Attack**: `维纳攻击.py`
- **Common Modulus Attack**: `共模攻击.py`
- **CRT Parameter Leak (`dp` / `dq`)**: `dp泄露.py`, `dp,dq.py`
- **Special Modulus Cases**: `基于N分解的RSA.py`, `N不互素.py`, `n是p的r次方.py`

> **Notice**: Any PEM files in this repository are strictly for local CTF practice and must never be reused in production systems.
