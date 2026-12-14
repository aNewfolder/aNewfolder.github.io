# 数学建模

- **任课教师**：谈之奕
- **学期**：2026-2027 秋冬学期

---

## 讲义下载

> 智云课堂总结讲义（PDF），按课次排列，点击下载。

- [第1讲 数学建模概论与PageRank模型（2026-09-27）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L01_20260927.pdf)
- [第2讲 PageRank的求解、投入产出模型与随机模型（2026-10-06）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L02_20261006.pdf)
- [第3讲 秘书问题的求解与差分方程、微分方程模型（2026-10-07）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L03_20261007.pdf)
- [第4讲 运筹学导论与数学规划建模（2026-10-11）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L04_20261011.pdf)
- [第5讲 数学规划案例与求解初步（2026-10-18）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L05_20261018.pdf)
- [第6讲 组合优化与计算复杂性初步（2026-11-01）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L06_20261101.pdf)
- [第7讲 NP完全性辨析与组合优化求解方法（2026-11-08）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L07_20261108.pdf)
- [第8讲 图论模型进阶：斯坦纳树、匹配、选址与着色（2026-11-15）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L08_20261115.pdf)
- [第9讲 图论收官与博弈论初步：拉姆齐数、割、网络流与纳什均衡（2026-11-21）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L09_20261121.pdf)
- [第10讲 博弈论进阶：极小极大定理、不动点证明、布雷斯悖论与纳什谈判（2026-11-29）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L10_20261129.pdf)
- [第11讲 回归预测专题与博弈论收官：塔木德破产分摊、棋类必胜策略、Chomp与稳定婚姻（2026-12-06）](https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com/pdf/math-modeling/L11_20261206.pdf)

## 春一周
### 密码学-秘密共享
Shamir 门限机制（t,n）

Shamir 门限机制是 Adi Shamir 于 1979 年提出的一种**秘密共享（Secret Sharing）方案**，核心思想是：**把一个秘密拆成 n 份分片，交给 n 个人，任意 t 个或更多人合作才能还原秘密，而少于 t 个人（哪怕知道 t−1 份）对秘密一无所知。**

#### 数学原理

核心工具是**多项式插值**（拉格朗日插值）。在有限域 GF(p) 上：

1. **构造多项式**：设秘密为 s，随机选取系数 a₁, a₂, …, a_{t−1}，构造 t−1 次多项式：

$$f(x) = s + a_1 x + a_2 x^2 + \cdots + a_{t-1} x^{t-1}$$

   常数项 f(0) = s 就是秘密本身，其余系数完全随机。

2. **生成分片**：计算 n 个点 (x_i, y_i) = (i, f(i))，i = 1, 2, …, n，每个点交给一个参与者。

3. **还原秘密**：任意 t 个分片持有者把他们的点代入拉格朗日插值公式：

$$f(0) = \sum_{i=1}^{t} y_i \prod_{j \neq i} \frac{x_j}{x_j - x_i}$$

   即可唯一求出 f(0)，即秘密 s。

t−1 个点只能约束一个 t−1 次多项式的部分自由度，穿过这 t−1 个点的多项式有无穷多个（在有限域上也有 p 种），f(0) 可以是域里的**任何值且概率均等**。这就是**信息论安全性（完美保密）**：不依赖计算困难假设，而是从根本上没有泄露任何信息——这与 RSA 这类"难以破解但理论上可破解"的密码体制有本质区别。
