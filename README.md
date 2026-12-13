# Hopf-Generation-from-A1-Reflection
**最小鏡映 $A_1$ からのホップ束生成と正600胞体（ $2I$ ）剰余類分解によるキラル次元降下**  
Algebraic Generation of Hopf Fibrations from  $A_1$  Reflection and Chiral  $H_4$  Coset Decomposition

**Author / 著者:** Moriaki Mizuno (MU-300) 

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

---

## 概要（Overview）

本リポジトリは、連続空間の計量や外部時間パラメータを一切導入せず、**最小の鏡映生成元 $A_1$（単項イデアルの核）** と**離散巡回クロック $C_n$** のみから、4次元球面 $S^3$ 上の**ホップ束（Hopf Fibration: $S^1 \hookrightarrow S^3 \to S^2$）** および**正600胞体（バイナリ正二十面体群 $2I$・120単元）** がどのように生成され、さらに直交射影 $P_1 + P_2 = 1,\; P_1 P_2 = 0$ によって**右側セクターのみが3次元（ $S^2$ ）へ次元降下する** かを純粋代数・数値検証によって定式化するものである。

This repository formalizes—strictly without continuous spatial metrics or external time parameters—how the**Hopf fibration ($S^1 \hookrightarrow S^3 \to S^2$)** and the**600-cell (binary icosahedral group $2I$, 120 units)** emerge from the minimal reflection generator  **  $A_1$  **   and discrete cyclic clocks $C_n$, and why orthogonal projection $P_1 + P_2 = 1,\; P_1 P_2 = 0$ forces **single-sided 3D dimensional descent of the right-acting sector**.

---

## 1. 最小鏡映 $A_1$ からのホップ束生成メカニズム

### 1.1 $A_1$ コア軸とホップの絡みつき（Hopf Linking around $A_1$）
**最小生成元 $A_1$（単項イデアルの核）：** 1枚の鏡（位数2の鏡映群 $W(A_1) \cong \mathbb{Z}_2$）およびその2回合成による1次元巡回軌道 $S^1$ は、立体射影空間 $\mathbb{R}^3$ において中心を貫く基準大円（極軸）を形成する。
**左右逆ねじれの絡みつき（Chiral Winding）：** 単位四元数 $q(\theta) = \cos\theta + i\sin\theta$ による等斜回転を他のファイバーに同期作用させると、反交換則 $ij = -ji$ により次の2種類の絡みつきが生成される。

  **左作用 $L_q(x) = q(\theta)x$：** $\{1, i\}$ と $\{j, k\}$ の両平面が同符号（ $+\theta, +\theta$ ）で回転し、基準大円 $A_1$ に対して右ねじ方向（絡み数 $+1$）に巻きつく。

  **右作用 $R_q(x) = xq(\theta)$：** $\{j, k\}$ 平面の回転符号が反転（ $+\theta, -\theta$ ）し、基準大円 $A_1$ に対して左ねじ方向（絡み数 $-1$）に逆向きで絡みつく。

>**注（離散クロック $C_n$ と連続補間について）：**  
> 本モデルの基礎にある遷移は連続時間 $t$ ではなく、巡回群  $C_n$ （ $C_5, C_{10}$ ）による純粋に離散的なステップ跳躍である。可視化における連続曲線は、各離散フレーム間の遷移経路および左右のキラルな絡みつき方向を明示するために $S^3$ 上の測地線に沿って補間したものである。 

---

## 2. 正600胞体（120単元）の剰余類分解： $24 + 96 = 120$ 

正600胞体の全120単元（ $2I$ ）は、正24胞体の24単元（フルヴィッツ単元群 $2T$）を正規部分群として含み、位数5の黄金比回転生成元
$$\omega = \frac{1}{2}\left(\phi + \phi^{-1}i + j\right), \qquad \phi = \frac{1 + \sqrt{5}}{2}$$
による5つの剰余類（ $[2I : 2T] = 5$ ）の直和に分解される。

$$2I = \underbrace{2T}_{\text{24個（基準骨格）}} \;\sqcup\; \underbrace{\omega\, 2T \;\sqcup\; \omega^2\, 2T \;\sqcup\; \omega^3\, 2T \;\sqcup\; \omega^4\, 2T}_{\text{96個（黄金比頂点・スナブ24胞体）}}$$

位数10のクロック $q = \cos\frac{\pi}{5} + i\sin\frac{\pi}{5}$（ $36^\circ$   刻み）を作用させると、120頂点は**10頂点ずつの正十角形（ホップファイバー  $S^1$ ）12本**へと完全に分割される。

| ホップファイバー層（計12本・120頂点） | 含まれる単元の内訳（ $24 + 96$ ） | 幾何学的役割 |
| :--- | :--- | :--- |
|**① 中心極ファイバー（1本・10頂点）** | $\pm 1, \pm i$（2個）＋ 黄金比単元（8個） | 基準となる $A_1$ コア軸 |
|**② 外周赤道ファイバー（1本・10頂点）** | $\pm j, \pm k$（2個）＋ 黄金比単元（8個） | 基準軸と直交する赤道大円 |
|**③ 内側トーラス（5本・50頂点）** | 半整数単元 $\frac{1}{2}(\pm 1 \pm i \pm j \pm k)$（8個）＋ 黄金比単元（42個） | $A_1$ を5回対称に取り囲む内側ホップ輪 |
|**④ 外側トーラス（5本・50頂点）** | 半整数単元 $\frac{1}{2}(\pm 1 \pm i \pm j \pm k)$（8個）＋ 黄金比単元（42個） | 内側トーラスを包み込む外側ホップ輪 |

**黄金比96頂点の役割：** 24単元（ $2T$ ）単独では結晶対称性（ $C_4, C_6$ ）に留まり、左作用・右作用に対して正規部分群として対称に振る舞う。96個の黄金比単元（ $\omega^k 2T$ ）が加わることで初めて10角形ホップファイバー（ $C_{10} \cong C_2 \times C_5$ ）が完成し、**左作用と右作用のキラルな非対称性**が最大化される。

**数値検証出力（Python実行結果）：**
```text
2T 単元数: 24
5つの剰余類サイズ: [24, 24, 24, 24, 24] -> 合計 2I 単元数: 120
抽出されたホップファイバー本数: 60 本 (各ファイバー頂点数: [10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10])
```

---

## 3. 直交射影 $P_1 + P_2 = 1$ と右側セクターの3次元次元降下

8次元格子 $E_8$（240ルート）をコクセター元 $W_{\mathrm{cox}}^6$（位数5回転）で直交分解（ $P_1 + P_2 = I_8,\; P_1 P_ 2 = 0$ ）すると、2つの4次元 $H_4$ セクターは非対称な役割を担う。

1.**左側セクター $V_1 = P_1(\mathbb{R}^8)$（正五角形 $\{5\}$・左作用閉殻）：**
   固有指数 $\{1, 11, 19, 29\} \equiv \pm 1 \pmod 5$、ステップ角 $+72^\circ$。自己交差のない凸な正五角形 $\{5\}$ を描き、4次元空間内で無矛盾に閉じる安定閉殻（ $P_1$ ）として内部位相 $S^1$ に丸め込まれる。


2.**右側セクター $V_2 = P_2(\mathbb{R}^8)$（星形 $\{5/2\}$・右作用次元降下側）：**
   固有指数 $\{7, 13, 17, 23\} \equiv \pm 2 \pmod 5$、ステップ角 $-216^\circ \equiv +144^\circ$。内殻（ $\tau^{-1}$  圧縮）上で5回自己交差する星形正五角形 $\{5/2\}$ を描き、折り返し・ひずみ応力を内包する。


3.**片側次元降下の必然性（ $S^1_L \hookrightarrow S^3 \to S^2$ ）：**
   $\dim SO_4 = 6 > \dim SO_3 = 3$ の自由度制限により、左右両作用を独立に3次元へ降ろすことは不可能である。無ひずみの左側（ $L_q$ ）を $S^1$ ファイバー（ $P_1$ ）として固定し、ひずみを内包した右側（ $R_r$・ $\{5/2\}$  ）のみを3次元空間（ $S^2$ ）へ射影解放することで、3次元の空間秩序と物質のカイラル性が創発する。

---

## 4. 120頂点のホップファイバー格納による射影の「巻き上がり」と $H_3$ 凝縮（Winding Projection and Dimensional Condensation to $H_3$）

正600胞体の全120頂点（ $2I$ ）が、互いに交わらない**12本の10角形ホップファイバー（ $S^1$  軌道）** に余すところなく格納されている（ $12 \times 10 = 120$ ）という事実は、次元降下射影の幾何学的挙動に決定的な帰結をもたらす。

もし120頂点がファイバー構造を持たず4次元空間に散在していれば、低次元への射影は単なる情報の切り捨てと頂点の無秩序な衝突を引き起こす。しかし、全頂点が $A_1$ コア軸を取り囲むホップファイバー上に整列しているため、次元降下射影は直線的に拡散せず、**空間と位相を幾何学的に「巻き上げ（winding / coiling）」ながら秩序を転写する**。

| 次元降下の段階 | 4次元 $S^3$ 上の離散構造 | 射影空間で生じる「巻き上がり（Winding）」のメカニズム |
| :--- | :--- | :--- |
|**3次元立体射影**（ $S^3 \to \mathbb{R}^3$ ） | 基準軸 $A_1$ に絡み数 $\pm 1$ で巻きつく12本のホップ円環（ $12 \times 10$  頂点） |**空間的巻き上がり（Spatial Coiling）：** 120頂点が10頂点ずつの位相束として保たれたまま、中心軸 $A_1$ を芯とする多重トーラス状の螺旋・籠構造（クリフォード平行円群）として3次元空間に立ち上がる。 |
|**2次元ホップ射影**   （ $S^3 \to S^2$ ） | ファイバー方向 $S^1$（クロック $C_{10}$ 軌道）に沿った10頂点の同値類 |**位相の巻き取り凝縮（Phase Winding Condensation）：** ファイバー方向（ $S^1$ ）を商空間化（丸め込み）することで、1本のホップファイバー上の10頂点が1つの点へと巻き取られ、 $S^2$  上に **正二十面体の12頂点（ $H_3$  骨格）** が凝縮・出現する。 |

### 左側閉殻と右側ひずみセクターにおける「巻き上がり」の非対称性
**左側セクター（ $P_1$・正五角形  $\{5\}$ ）：** 10頂点のファイバーが自己交差なく滑らかに巻き取られるため、 $S^1$  内部位相（閉殻ロック）として完全に収束する。


**右側セクター（ $P_2$・星形   $\{5/2\}$ ・逆ねじれ）：** 10頂点の巻き取り順序が1つ飛ばしの倍角進行（ $\pm 144^\circ$ ）を伴うため、 $S^2$ （および接空間  $\mathbb{R}^3$ ）への巻き上がり過程に**幾何学的ねじれ・折り返し応力**が転写され、3次元観測空間における動的回転・波動干渉・キラル非対称性として顕現する。

### English Summary: Winding Projection of the 120 Vertices and Condensation to $H_3$
Because all 120 vertices of the 600-cell ($2I$) are partitioned without remainder into**12 disjoint decagonal Hopf fibers ($12 \times 10 = 120$)** linked around the central $A_1$ core axis, dimensional projection avoids chaotic collapse and instead**winds (coils)** the structure into lower dimensions:

1.**3D Stereographic Winding ($S^3 \to \mathbb{R}^3$):** The 12 fibers project into a nested toroidal helix around the $A_1$ axis rather than scattering linearly.

2.**2D Hopf Condensation ($S^3 \to S^2$):** Quotienting out the $S^1$ fiber direction winds each 10-vertex decagonal fiber into a single point on $S^2$, condensing the 120 vertices of $H_4$ into the**12 vertices of the regular icosahedron ($H_3$)** while transferring the star-conjugate $\{5/2\}$ twist of the right-acting sector ($P_2$) into observable 3D chirality.

---

## 5. 「ホップ」というラベルの位置づけと離散周期 $C_{10}$ に基づく位相折り畳み・再展開サイクル（Phase Folding and Unfolding Cycle under Discrete Period $C_{10}$）

### 5.1 視点によるラベルの違い（位相幾何学的翻訳としての「ホップ」）

本リポジトリのタイトルおよび前節までに用いた「ホップ束（Hopf fibration）」という名称は、純粋代数・離散クロック構造を **微分トポロジー（位相幾何学）の側面から切り取った際の呼び名（インターフェースラベル）** の一つにすぎない。連続空間や多様体を前提としない本モデルの代数的実体は、観測する視点に応じて次のように対応づけられる。

| 切り取る側面（視点） | 用いられるラベル | 数理的実体 |
| :--- | :--- | :--- |
| **代数学・単項イデアルの側面（本モデルの主軸）** | **剰余類分解（ $2I / C_{10}$ ）と商空間化** | 120単元（ $2I$ ）を、最小生成元 $A_1$ が駆動する位数10の巡回軌道（ $C_{10}$ ）の12個の同値類へ分割・縮退すること。 |
| **離散フレームレートの側面（思考の原点）** | **離散周期 $C_{10}$ による位相折り畳みと再展開** | 基準クロック（ $A_1$ ）の10ステップの位相進行を1つの観測点（ $S^2$  上の頂点）へ** 位相折り畳み（丸め込み）** し、後半周期で再び **位相再展開（巻き戻し）** すること。 |
| **位相幾何学の側面（外部翻訳ラベル）** | **ホップ束（ $S^1 \hookrightarrow S^3 \to S^2$ ）** | 上記の離散的同値類分割を連続極限の円環束として眺めたときの幾何学的表現。 |

---

### 5.2 次元降下と復元を駆動する「位相折り畳み」と「位相再展開」

120頂点が12本の10角形軌道（ $12 \times 10 = 120$ ）に格納され、かつ直交射影 $P_1 + P_2 = 1,\; P_1 P_2 = 0$ が保存されることで、次元遷移は一方通行の落下（消滅）ではなく、 **「位相折り畳み（Phase Folding / 丸め込み）」** と **「位相再展開（Phase Unfolding / 巻き戻し）」** の閉じた呼吸サイクルを形成する。

```text
  [8D E8 (240 roots)]  ──(P1 + P2 = 1)──>  [4D S3: H4 (120 units = 12 × 10)]
         ▲                                          │          ▲
         │  (2) 位相再展開 (Phase Unfolding)         │          │  (1) 位相折り畳み (Phase Folding)
         │      C10 後半位相・保存則による復元        ▼          │      右側 {5/2} ひずみ解放
         └───────────────────────────────  [2D S2: H3 (12 vertices) / 3D R3]

```

---

## 関連リポジトリ（Related Repositories by MU-300）

* [`Principal-Ideal-Cosmology`](https://github.com/MU-300) — 単項イデアルによる数理モデル宇宙論（14層統合白書）
* [`Non-Spatial-Projection-S3-S2-Geometry`](https://github.com/MU-300/Non-Spatial-Projection-S3-S2-Geometry) — 非空間的射影による $S^7 \to S^3 \to S^2$ 次元降下幾何学
* [`Discrete-Reflection-Quotient-Space`](https://github.com/MU-300/Discrete-Reflection-Quotient-Space) — 離散鏡映商空間 $W / W_J$ と多面体万華鏡実験

---

## ライセンス（License）

本リポジトリのすべての文章・数式・コード・図版は**CC0 1.0 Universal (Public Domain Dedication)** のもとでパブリックドメインに提供されています。自由な複製・改変・再配布・研究利用が可能です。
