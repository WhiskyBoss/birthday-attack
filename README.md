# 生日攻擊與雜湊碰撞實驗室 (birthday-attack)

Educational/defensive security demo (zh-Hant UI, single-file, no dependencies).

- Real birthday probability math: `1 - exp(-n(n-1)/2N)`, calculator + chart for 32/64/128/256-bit hashes.
- Live collision search on a truncated (12–24 bit, deliberately weak teaching) FNV-1a hash with progress.
- Expected trials `sqrt(pi*N/2)`, n-for-probability, and a hash-size vs collision-security table (MD5/SHA-1 broken, SHA-256 safe).

Open `index.html` in a browser. Educational only.
