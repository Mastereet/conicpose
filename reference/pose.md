# 椭圆环多视图相对位姿、错配剔除与 track 构建的纯理论闭环

## 0. 范围、输入与前提

本文只讨论**可检索文献支持的理论链条**，不引入新的经验代价函数。设每个物理目标都是同一平面上的两条同心圆，已知半径为 \(r_{\mathrm{in}}, r_{\mathrm{out}}\)，记半径比 \(\rho=r_{\mathrm{in}}/r_{\mathrm{out}}\in(0,1)\)。对第 \(v\) 个视图中第 \(k\) 个候选圆环，单视图拟合已经给出两条像平面二次曲线 \(\tilde{\mathbf C}_{\mathrm{in}}^{(v,k)},\tilde{\mathbf C}_{\mathrm{out}}^{(v,k)}\) 及其椭圆参数。本文的目标是：在这些观测之上，给出多视图相对位姿、错误匹配剔除、以及 track 构建的**纯理论闭环**。若相机内参 \(\mathbf K\) 未知，则只能讨论 projective / plane-induced motion；只有 \(\mathbf K\) 已知时，才讨论 Euclidean 相对位姿。以上前提直接对应于经典多视图几何与 coplanar conics 标定理论。 [R1, R2, R3]

本文区分两种几何层级。其一是**单环局部平面模型**：每个物理圆环 \(k\) 自身定义一个局部平面坐标系 \(\Pi_k\)，适用于不知道整板布局、但知道该 ring 半径的情形。其二是**公共支撑平面模型**：多个圆环位于同一公共平面 \(\Pi\) 上，圆心布局可以已知，也可以未知；适用于用多个 ring tracks 联合求解视图间单应与相对位姿的情形。二者都建立在同一个平面圆锥曲线投影模型上。 [R1, R2]

## 1. 圆环的平面二次曲线模型

在平面齐次坐标 \(\mathbf X=[X,Y,1]^\top\) 下，半径为 \(r\) 的世界圆可写为

\[
\mathbf X^\top \mathbf C(r)\,\mathbf X = 0,
\qquad
\mathbf C(r)=
\begin{bmatrix}
1&0&0\\
0&1&0\\
0&0&-r^2
\end{bmatrix}.
\]

这正是 concentric-circle 文献中使用的标准圆矩阵形式；若平面到第 \(v\) 个视图的单应为 \(\mathbf H_v\)，则其像平面投影满足

\[
\tilde{\mathbf C}^{(v)}(r)\equiv \mathbf H_v^{-\top}\,\mathbf C(r)\,\mathbf H_v^{-1}.
\]

上式是平面圆锥曲线在单应下的标准变换律。于是一个圆环观测并不是“两个孤立椭圆”，而是“一个已知尺度的同心圆对在单应下的联合投影”。 [R2, Eq. (7); R3, Eq. (3)–(5); R1]

对图像 conic 的点式与对偶式，Josephson–Kahl 采用

\[
\mathbf x^\top \mathbf c\,\mathbf x = 0,
\qquad
\mathbf l^\top \mathbf c^{\ast}\,\mathbf l = 0,
\qquad
\mathbf c^{\ast}=\mathbf c^{-1},
\]

并在 3D–2D 对偶投影下给出

\[
\lambda\,\mathbf l = \mathbf P\,\mathbf L\,\mathbf P^\top .
\]

这说明圆锥曲线既可以用点式约束边界，也可以用对偶式约束切线；后文的“切线恢复真实圆心投影”和“多视图联合一致性”都依赖这一对偶框架。 [R6]

记经过真实圆心恢复后得到的圆心投影为 \(\tilde{\mathbf o}^{(v,k)}\)。则单个 ring observation 的几何原语应写成

\[
\mathbf a_k^{(v)}=
\bigl(
\tilde{\mathbf C}_{\mathrm{in}}^{(v,k)},
\tilde{\mathbf C}_{\mathrm{out}}^{(v,k)},
\tilde{\mathbf o}^{(v,k)}
\bigr),
\]

而不是只保留两个椭圆中心。这个三元组才是后续 pose / outlier rejection / track 的理论输入。 [R3, R4]

## 2. 为什么不能直接使用椭圆中心

Hao 等把图像椭圆写成一般二次曲线

\[
\mathbf X^\top \mathbf Q\,\mathbf X = 0,
\qquad
\mathbf Q=
\begin{bmatrix}
a & b/2 & d/2\\
b/2 & c & e/2\\
d/2 & e/2 & f
\end{bmatrix},
\quad
\mathbf X=[x,y,1],
\]

其椭圆中心坐标满足

\[
x_{ec}=\frac{2cd-be}{b^2-4ac},
\qquad
y_{ec}=\frac{2ae-bd}{b^2-4ac}.
\]

若再把透视投影下的世界圆写成 \(\mathbf Q=\mathbf\Omega^\top\mathbf C(r)\mathbf\Omega\)，则椭圆中心还可重写为

\[
x_{ec}=\frac{C+r^2D}{A+r^2B},
\qquad
y_{ec}=\frac{E+r^2F}{A+r^2B},
\]

其中 \(A,B,C,D,E,F\) 只与单应元素有关。这个改写直接说明：**椭圆中心显式依赖圆半径 \(r\)**。因此，来自同一物理圆环的内外两条投影椭圆一般不会共心；把椭圆中心直接当成真实圆心投影，会引入系统偏差。 [R3, Eq. (1)–(9)]

这种系统偏差正是 photogrammetry 中长期讨论的 **eccentricity error**。Ahn 等明确指出：当物体平面与像平面不平行时，椭圆中心与真实圆心投影不一致，这会引入系统几何测量误差。Kim 等进一步证明：一族与固定圆同心的世界圆，其投影中心的轨迹是一条经过“真实圆心投影”和 horizon point 的直线；若世界平面与像平面平行，则该 horizon point 退化到无穷远，投影中心与真实圆心投影才会重合。Hao 等则给出了与之兼容的代数表达和数值验证。 [R4, Thm. 1; R5; R3]

## 3. 真实圆心投影的恢复

Hao 等给出了一条只用射影直线-切线关系的线性恢复链。设 \(\mathbf E_1,\mathbf E_2\) 是内外两条投影椭圆，\(\tilde{\mathbf x}_3,\tilde{\mathbf x}_4,\tilde{\mathbf x}_5,\tilde{\mathbf x}_6\) 为辅助直线与两椭圆的切点，则对应切线为

\[
\mathbf l_1' = \mathbf E_1\tilde{\mathbf x}_3^{\top},
\qquad
\mathbf l_2' = \mathbf E_1\tilde{\mathbf x}_4^{\top},
\]
\[
\mathbf l_4' = \mathbf E_2\tilde{\mathbf x}_5^{\top},
\qquad
\mathbf l_5' = \mathbf E_2\tilde{\mathbf x}_6^{\top},
\]

并有

\[
\tilde{\mathbf x}_1=\mathbf l_1'\times \mathbf l_2',
\qquad
\tilde{\mathbf x}_2=\mathbf l_4'\times \mathbf l_5',
\]
\[
\mathbf l_3' = \tilde{\mathbf x}_1\times \tilde{\mathbf x}_2,
\qquad
\tilde{\mathbf x}_8 = \mathbf l_3'\times \mathbf l_7'.
\]

其中 \(\mathbf l_7'\) 是由两椭圆中心确定的直线，\(\tilde{\mathbf x}_8\) 即真实圆心投影。由于该构造只用到“切线在射影变换下保持切线”和“直线交点/交线在射影下保持 incidence”的事实，它比直接取椭圆中心更适合作为后续两视图与多视图几何的特征点。 [R3, Eq. (10)–(15); R6]

Hao 的 slope 公式还给出

\[
k=\frac{BE-AF}{BC-AD},
\qquad
(x_c,y_c)=\left(\frac{C}{A},\frac{E}{A}\right),
\]

说明真实圆心投影与两条投影椭圆中心三点共线。与 Kim 的 Theorem 1 合并后，可把“真实中心恢复”理解为：从两个依赖半径的椭圆中心中，反求那个**与半径无关**的公共投影中心。 [R3, Eq. (7)–(9); R4]

## 4. 单视图内：如何判定一对椭圆是否可能来自同一已知尺度圆环

Cai–Wu 对两 coplanar conics 给出三类 projective invariants，其中最常用的是迹型不变量与广义特征值比：

\[
I_{12}=\mathrm{Trace}(\mathbf C_1^{-1}\mathbf C_2),
\qquad
I_{21}=\mathrm{Trace}(\mathbf C_2^{-1}\mathbf C_1),
\]
\[
\lambda_1/\lambda_3,
\qquad
\lambda_2/\lambda_3,
\]

其中 \(\lambda_1,\lambda_2,\lambda_3\) 是 conic pair \((\mathbf C_1,\mathbf C_2)\) 的广义特征值。它们在 plane homography 下保持不变，因此是 view 内判定“这两条椭圆是否可能来自同一圆环”的必要条件。 [R2, Eq. (4)–(6)]

把标准圆矩阵

\[
\mathbf C_{\mathrm{in}}=\mathrm{diag}(1,1,-r_{\mathrm{in}}^2),
\qquad
\mathbf C_{\mathrm{out}}=\mathrm{diag}(1,1,-r_{\mathrm{out}}^2)
\]

直接代入广义特征值方程

\[
\det(\mathbf C_{\mathrm{in}}-\lambda\mathbf C_{\mathrm{out}})=0,
\]

得到

\[
(1-\lambda)^2(\lambda r_{\mathrm{out}}^2-r_{\mathrm{in}}^2)=0,
\]

故理想 concentric ring pair 的广义特征值为

\[
\lambda_1=1,
\qquad
\lambda_2=1,
\qquad
\lambda_3=\rho^2.
\]

因此，理想圆环的广义特征值比签名就是 \(\{1,1,\rho^2\}\)（若交换内外次序，则为 \(\{1,1,\rho^{-2}\}\)）。这不是新公式，而是把 [R3] 的标准圆模型直接代入 [R2] 的 invariant 定义所得出的代数结果。 [R2, Eq. (5); R3, Eq. (3)]

但这里必须强调一条边界：Cai–Wu 明确指出，projective invariants 对 plane conic pairs **只给必要条件，不给充分条件**。也就是说，不同的 conic pairs 可能共享同一个 invariant set。因此，单视图内的 ring 合法性必须至少联合三类条件：一是半径比签名与 \(\rho\) 相容；二是真实圆心投影可以从两椭圆中一致恢复；三是恢复出的真实圆心投影与两椭圆中心满足共线约束。仅凭 invariants 本身，不能完成最终判定。 [R2, §4.2; R3; R4]

## 5. 单个 ring track 直接生成相对位姿：局部平面分支

若把每个物理圆环 \(k\) 都看成其自身局部平面 \(\Pi_k\) 上的一个已知模型，则该模型正是两条完全已知的同心圆 \(\mathbf C_{\mathrm{in}},\mathbf C_{\mathrm{out}}\)。对第 \(v\) 个视图的观测 \(\mathbf a_k^{(v)}\)，其 plane-to-image homography \(\mathbf H_{v,k}\) 必须同时满足

\[
\tilde{\mathbf C}_{\mathrm{in}}^{(v,k)} \equiv \mathbf H_{v,k}^{-\top}\mathbf C_{\mathrm{in}}\mathbf H_{v,k}^{-1},
\qquad
\tilde{\mathbf C}_{\mathrm{out}}^{(v,k)} \equiv \mathbf H_{v,k}^{-\top}\mathbf C_{\mathrm{out}}\mathbf H_{v,k}^{-1}.
\]

Cai–Wu 指出：当两条模型 conics 全部已知时，这组方程对应“10 个约束对 8 个 homography 未知量”以及“10 个约束对 6 个 pose 未知量”；其 Proposition 1 进一步给出：两 coplanar conics 只要提供四个有效约束，就能恢复 world-to-image homography（至一个 transformation）。因此，一个已知尺度的 concentric ring 在理论上足以生成有限个 homography / pose 候选。 [R2, Eq. (7), Prop. 1]

若相机内参已知，则世界平面 \(Z=0\) 上有

\[
\mathbf H_{v,k}=\mathbf K[\mathbf r_{1,vk},\mathbf r_{2,vk},\mathbf t_{vk}],
\]

这给出相机相对于 ring 局部平面的外参；若改在两视图之间直接写 plane-induced homography，则 Malis–Vargas 使用的 calibrated form 为

\[
\mathbf G = \gamma\,\mathbf K(\mathbf R+\mathbf t\,\mathbf n^\top)\mathbf K^{-1},
\]

其中 \(\mathbf t\) 已按参考平面深度归一化，\(\mathbf n\) 是参考平面法向。两种写法都表明：单个 ring 的 full conic pair 可以生成有限个 Euclidean pose 候选。 [R2, Eq. (1); R8, Eq. (1)–(2)]

这里还存在一个经常被忽略、但必须写清楚的边界：由于圆矩阵

\[
\mathbf C(r)=\mathrm{diag}(1,1,-r^2)
\]

对任意平面内旋转

\[
\mathbf S(\phi)=
\begin{bmatrix}
\cos\phi&-\sin\phi&0\\
\sin\phi& \cos\phi&0\\
0&0&1
\end{bmatrix}
\]

都满足

\[
\mathbf S(\phi)^\top\mathbf C(r)\mathbf S(\phi)=\mathbf C(r),
\]

故若 \(\mathbf H_{v,k}\) 是合法解，则 \(\mathbf H_{v,k}\mathbf S(\phi)\) 也是合法解。也就是说，**单个 uncoded concentric ring 的绝对 pose 带有一个关于平面法向的 in-plane rotational gauge**。但这个 gauge 在同一 ring 的两视图相对位姿中会相互抵消，因此并不妨碍 inter-view relative pose 求解。上式只是把标准圆矩阵的不变性写显式。 [R3; R2]

设两视图 \(i,j\) 都看到了同一 ring \(k\)，且在该 ring 局部平面下的相机外参分别是

\[
\mathbf X_{c,i}=\mathbf R_{ik}\mathbf X_{\Pi_k}+\mathbf t_{ik},
\qquad
\mathbf X_{c,j}=\mathbf R_{jk}\mathbf X_{\Pi_k}+\mathbf t_{jk}.
\]

消去 \(\mathbf X_{\Pi_k}\) 后可得两视图相对位姿

\[
\mathbf R_{ji}^{(k)} = \mathbf R_{jk}\mathbf R_{ik}^\top,
\qquad
\mathbf t_{ji}^{(k)} = \mathbf t_{jk}-\mathbf R_{jk}\mathbf R_{ik}^\top\mathbf t_{ik}.
\]

这是标准外参定义的直接代数推论，不引入任何新假设。于是，每一个正确的 ring track 都会给同一 view pair 贡献一个相对位姿候选。 [R1, R2]

但是 homography decomposition 并不天然唯一。Malis–Vargas 证明：可先用 **reference-plane non-crossing**

\[
1+\mathbf n^\top \mathbf R^\top \mathbf t > 0
\]

排除一半数学解，再用 **reference-point visibility**

\[
\mathbf m^{\ast\top}\mathbf n^{\ast}>0,
\qquad
\text{等价地 } \mathbf m^\top(\mathbf R\mathbf n)>0,
\]

继续排除不可见解；其中 \(\mathbf m^{\ast}=\mathbf K^{-1}\mathbf p^{\ast}\) 是 reference image point 的归一化坐标。故对 ring track \(k\) 在视图 \(i,j\) 上的分解结果，只保留满足物理可行性的候选集合 \(\mathcal P_{ij}^{(k)}\)。 [R8, Eq. (5)–(6), (16)]

在刚体场景中，同一 view pair \((i,j)\) 的真实相对位姿与具体 ring 索引 \(k\) 无关。因此，若若干 ring tracks 都是正确的，则它们各自得到的可行集合 \(\mathcal P_{ij}^{(k)}\) 必须存在共同一致的相对位姿；反之，与共识位姿不相容的 ring match 就应被剔除。换言之，**“多 ring 共享同一 inter-view motion”本身就是一个极强的错误匹配剔除准则**。 [R1, R2, R8]

## 6. 公共平面分支：多 ring 联合估计 homography 与相对位姿

若多个 ring 位于同一公共平面 \(\Pi\) 上，记第 \(k\) 个 ring 的世界圆心为 \(\mathbf X_k=[X_k,Y_k,1]^\top\)。则第 \(v\) 个视图的 plane-to-image homography \(\mathbf H_v\) 满足

\[
\tilde{\mathbf o}_k^{(v)}\sim \mathbf H_v\mathbf X_k,
\]
\[
\tilde{\mathbf C}_{\mathrm{in},k}^{(v)} \equiv \mathbf H_v^{-\top}\mathbf C_{\mathrm{in},k}\mathbf H_v^{-1},
\qquad
\tilde{\mathbf C}_{\mathrm{out},k}^{(v)} \equiv \mathbf H_v^{-\top}\mathbf C_{\mathrm{out},k}\mathbf H_v^{-1}.
\]

若平面上各 ring centers 的世界布局 \(\{\mathbf X_k\}\) 已知，则每个视图只要有至少四个不共线的正确 center correspondences，就可先从点对应求 \(\mathbf H_v\)，再由 \(\mathbf H_v=\mathbf K[\mathbf r_{1,v},\mathbf r_{2,v},\mathbf t_v]\) 恢复该视图的 Euclidean pose。Cai–Wu 明确写出“已知四个 coplanar points 对应可求 2D homography”，并给出同一平面下的 pose–homography 关系。 [R2, Eq. (1); R2, §2.1]

若布局未知，但两视图之间已有至少四个不共线的正确 ring-center tracks，则可先估计 inter-view homography \(\mathbf H_{ji}\)，再从该 plane-induced homography 求两视图间相对运动。这里要写清楚一个边界：若只使用 centers 而完全丢弃 full conics，则存在 2D projective gauge

\[
\tilde{\mathbf o}_k^{(v)}\sim \mathbf H_v\mathbf X_k
= (\mathbf H_v\mathbf A^{-1})(\mathbf A\mathbf X_k),
\qquad
\mathbf A\in \mathrm{PGL}(3),
\]

因此 center tracks 单独只能恢复到平面 projective gauge；要得到 metric pose，必须引入已知尺度的 conic constraints 或已知的中心布局。也正因为如此，在圆环问题中，full conic pair 不能被简单降成“只用中心点”。 [R1, R2]

## 7. 两视图极几何只作为辅助验证，而不是纯平面主模型的替代品

Hartley–Zisserman 给出的两视图基本关系是

\[
\mathbf x'^\top \mathbf F\,\mathbf x = 0,
\]

并且若通过平面 \(\pi\) 的 transfer homography 为 \(\mathbf H_\pi\)，则

\[
\mathbf F=[\mathbf e']_{\times}\mathbf H_\pi.
\]

因此，一旦真实圆心投影 \(\tilde{\mathbf o}_k^{(v)}\) 已恢复，它就可以像普通点对应一样接受 epipolar 验证。这个结论并不要求点本身来自自然特征；它只要求该点确实是成像射线的一致投影。 [R1, Ch. 9]

但在纯平面场景中，几何验证的主模型仍然应是 **homography**。Schönberger–Frahm 在现代 SfM 的 geometric verification 中也明确把 planar scene 归于 homography 模型，而把一般运动归于 fundamental / essential matrix 模型。因此，在圆环全部共面的场景里，epipolar 几何更适合作为**外部辅助验证**，而不应替代 homography 主链。 [R9; R1]

若需要把内外边界直接作为 conic correspondence 引入 two-view geometry，则 Kahl–Heyden 证明：**一个 conic correspondence 给 fundamental matrix 两个独立约束；在 uncalibrated 情形，至少四个对应 conics 可估计 \(\mathbf F\)**。因此，圆环的 inner/outer conics 也能作为附加验证量进入两视图几何；只是对于“全部共面”的主问题，homography 仍然是首选模型。 [R7]

## 8. 错误椭圆环匹配的剔除：严格的必要条件链

对任意候选匹配 \((\mathbf a_p^{(i)},\mathbf a_q^{(j)})\)，理论上应按以下顺序串联已有几何条件。

第一层是**单视图合法性**：两端都必须各自满足“已知半径比的 conic-pair invariant 签名”与“真实圆心投影一致恢复”。这是 view 内剔除错误内外边界配对的必要条件。 [R2, R3, R4]

第二层是**局部 pose 一致性**：若采用单环局部平面分支，则两端各自得到的物理解候选集 \(\mathcal P_{ij}^{(k)}\) 必须与同一 view pair 上其他正确 tracks 的共识相容；若一个候选 pair 产生的相对位姿与现有共识位姿集合不相交，则该 pair 不能来自同一刚体运动。 [R1, R2, R8]

第三层是**公共平面 transfer 一致性**：若采用公共平面分支，则除了中心点传递

\[
\tilde{\mathbf o}_q^{(j)}\sim \mathbf H_{ji}\tilde{\mathbf o}_p^{(i)}
\]

之外，还必须同时满足双 conic transfer

\[
\tilde{\mathbf C}_{\mathrm{in},q}^{(j)} \equiv
\mathbf H_{ji}^{-\top}
\tilde{\mathbf C}_{\mathrm{in},p}^{(i)}
\mathbf H_{ji}^{-1},
\]
\[
\tilde{\mathbf C}_{\mathrm{out},q}^{(j)} \equiv
\mathbf H_{ji}^{-\top}
\tilde{\mathbf C}_{\mathrm{out},p}^{(i)}
\mathbf H_{ji}^{-1}.
\]

只要 inner 或 outer 任一 conic 无法被同一个 \(\mathbf H_{ji}\) 转移到对端观测，该匹配就不能进入同一 track。 [R2, Eq. (7); R1]

第四层是**物理可见性与极几何辅助约束**：若 homography 分解后没有任何候选满足 non-crossing 与 visibility，则该 pair 必错；若 \(\mathbf F_{ji}\) 已由外部特征或联合估计得到，则真实圆心投影还应满足

\[
\tilde{\mathbf o}_q^{(j)\top}\mathbf F_{ji}\tilde{\mathbf o}_p^{(i)}=0.
\]

这一步不是替代 homography，而是把 pose feasibility 与 epipolar feasibility 叠加起来，用于进一步剔除偶然满足单一条件的假匹配。 [R1, R8, R9]

综上，错误匹配的剔除不是依靠某一个“相似度分数”，而是依靠**同一组观测必须同时满足 ring 内部的射影不变量、真实圆心恢复、平面转移、物理分解可行性，以及（可选的）极几何一致性**。每一层都是文献已有条件；本文只把它们串成一条封闭的必要条件链。 [R1–R9]

## 9. track 的理论构建

设所有通过单视图 ring 合法性验证的观测节点集合为

\[
\mathcal V=\{\mathbf a_k^{(v)}\}.
\]

若来自两个不同视图的节点 \(\mathbf a_p^{(i)}\) 与 \(\mathbf a_q^{(j)}\) 通过了上一节的 pairwise geometry verification，则在图 \(\mathcal G=(\mathcal V,\mathcal E)\) 中连一条边。这个构造与 Schönberger–Frahm 所说的“geometrically verified image pairs + graph of image projections / scene graph”完全同构，只是这里的 primitive 从 point feature 换成了 ring observation。 [R9]

但 track 不能简单地定义成图连通分量，因为 Schönberger–Frahm 明确指出：一个错误的 pairwise match 就可能把多个独立 tracks 错误地合并在一起。故这里的 track 必须加入 cycle consistency 与 global model consistency。 [R9]

本文对 ring track 采用如下定义：一个候选集合 \(\mathcal T\subset\mathcal V\) 是有效 track，当且仅当：

1. \(\mathcal T\) 在每个视图中至多包含一个观测；
2. \(\mathcal T\) 在验证图中连通；
3. 对任意闭环 \(v_1\to v_2\to\cdots\to v_m\to v_1\)，若使用公共平面单应，则必须满足

\[
\mathbf H_{v_1v_m}\mathbf H_{v_mv_{m-1}}\cdots \mathbf H_{v_2v_1}\sim \mathbf I;
\]

若使用相对位姿，则令

\[
\mathbf T_{ji}=
\begin{bmatrix}
\mathbf R_{ji} & \mathbf t_{ji}\\
\mathbf 0^\top & 1
\end{bmatrix}\in SE(3),
\]

必须满足

\[
\mathbf T_{v_1v_m}\mathbf T_{v_mv_{m-1}}\cdots \mathbf T_{v_2v_1}=\mathbf I;
\]

4. \(\mathcal T\) 中全部观测能够被**同一个** world ring model 与一组视图单应 / 位姿联合解释。 [R1, R9]

若公共平面布局已知，则第 4 条可具体写为：对 track \(\mathcal T_k\) 所代表的世界圆心 \(\mathbf X_k\)，对所有 \(v\in\mathcal T_k\) 都有

\[
\tilde{\mathbf o}_k^{(v)}\sim \mathbf H_v\mathbf X_k,
\]
\[
\tilde{\mathbf C}_{\mathrm{in},k}^{(v)} \equiv \mathbf H_v^{-\top}\mathbf C_{\mathrm{in},k}\mathbf H_v^{-1},
\qquad
\tilde{\mathbf C}_{\mathrm{out},k}^{(v)} \equiv \mathbf H_v^{-\top}\mathbf C_{\mathrm{out},k}\mathbf H_v^{-1}.
\]

若布局未知而采用局部平面分支，则第 4 条等价为：对 track 中任意两视图，由该 track 给出的 relative pose 必须与同一 view pair 上其他正确 tracks 的共识一致。前者是“已知全局平面坐标”的写法，后者是“未知全局平面坐标”的写法，本质上都是同一个刚体-平面一致性要求。 [R1, R2, R8]

Josephson–Kahl 与 Mai 等都表明：conics 可以像 points / lines 一样进入多视图联合重建，并应由多视图联合一致性作最终裁决。因此，在理论闭环的最末端，一个 track 的接受准则不应是“它在某两个视图上局部合理”，而应是“它能被同一个多视图平面模型在全部视图上联合解释”。 [R6, R10]

## 10. 边界、退化与必须写明的限制

**边界 1：内参未知时不能谈唯一 Euclidean pose。** 若 \(\mathbf K\) 未知，则可以讨论 conic-pair 与平面单应的 projective 关系，但不能把它唯一提升为 Euclidean 相对位姿。只有 \(\mathbf K\) 已知时，\(\mathbf H=\mathbf K[\mathbf r_1,\mathbf r_2,\mathbf t]\) 或 \(\mathbf G=\gamma\mathbf K(\mathbf R+\mathbf t\mathbf n^\top)\mathbf K^{-1}\) 才能对应到 Euclidean motion。 [R1, R2, R8]

**边界 2：invariants 不是充分条件。** 它们只适合做必要性剪枝，不能单独完成 correspondence 判定。 [R2]

**边界 3：平行视图是特殊退化。** 当世界平面与像平面平行时，Kim 的 horizon point 退化到无穷远，椭圆中心与真实圆心投影重合；一般斜视下两者不重合，且偏差随半径增大而增大。任何依赖椭圆中心的高精度几何都必须显式区分这两种情形。 [R4; R3; R5]

**边界 4：translation scale 与 plane depth 耦合。** 在 plane-induced homography 分解中，平移通常只能恢复到与参考平面距离耦合的尺度；若没有已知的平面 metric（例如已知 ring 局部尺度或已知中心布局），translation 的绝对尺度不可辨。 [R8, R1]

**边界 5：只用 centers 会丢失 metric 信息。** 中心点 tracks 只给 point-homography 约束，而已知尺度的 ring shapes 才给 conic-level metric 约束；因此圆环问题里“先恢复真实中心，再把 full conics 一起保留”是理论上必须的，不是实现偏好。 [R1, R2, R3]

**边界 6：若只靠一个 isolated uncoded ring，则存在有限 pose / correspondence 歧义。** 消歧需要物理可见性、多个 rings 的运动共识、或已知的公共平面布局等额外约束。 [R2, R8]

## 11. 结论：面向 pose / outlier rejection / track 的理论闭环

对“已知半径的 concentric ring 在多视图中投影成椭圆环”这一问题，最稳妥的理论主链不是“直接用椭圆中心做匹配”，而是：

1. 用平面二次曲线模型表示 inner / outer rings；
2. 用 projective invariants 先做单视图内的必要性剪枝；
3. 用切线-对偶几何恢复真实圆心投影；
4. 在**单环局部平面分支**中，从每个正确 ring track 生成相对位姿候选，并用跨 tracks 的 rigid-motion consensus 剔除错配；
5. 在**公共平面分支**中，用真实圆心与 full conics 联合估计 / 验证 homography，再由 homography 求 pose，并用物理可见性剔除分解歧义；
6. 用 scene graph、cycle consistency 与 global model consistency 构造并清洗 tracks；
7. 最终只保留那些能被同一个 planar world model 在全部视图上联合解释的 tracks。

上述每一环都来自可检索文献的标准公式或其直接代数推论；本文没有引入新的经验式，只是把已有理论重排成一条面向“相对位姿—错配剔除—track 构建”的闭合链条。 [R1–R10]

---

## 参考文献

**[R1]** Richard Hartley, Andrew Zisserman. *Multiple View Geometry in Computer Vision*, 2nd ed. Cambridge University Press, 2004. 可检索关键词：Hartley Zisserman HZ book epipolar geometry fundamental matrix.

**[R2]** Shen Cai, Zhanhao Wu. “Camera calibration with coplanar conics: a unified explanation and ambiguity analysis.” *IPSJ Transactions on Computer Vision and Applications*, 10, Article 14, 2018. DOI: **10.1186/s41074-018-0050-y**.

**[R3]** Fei Hao, Jinjiang Su, Jingjing Shi, Chaohan Zhu, Jiatong Song, Yuntao Hu. “Conic tangents based high precision extraction method of concentric circle centers and its application in camera parameters calibration.” *Scientific Reports*, 11, Article 20686, 2021. DOI: **10.1038/s41598-021-00300-y**.

**[R4]** Jun-Sik Kim, Pierre Gurdjos, In-So Kweon. “Geometric and Algebraic Constraints of Projected Concentric Circles and Their Applications to Camera Calibration.” *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 27(4): 637–642, 2005. DOI: **10.1109/TPAMI.2005.80**.

**[R5]** S. J. Ahn, H.-J. Warnecke, R. Kotowski. “Systematic Geometric Image Measurement Errors of Circular Object Targets: Mathematical Formulation and Correction.” *The Photogrammetric Record*, 16(93): 485–502, 1999. DOI: **10.1111/0031-868X.00138**.

**[R6]** Klas Josephson, Fredrik Kahl. “Triangulation of Points, Lines and Conics.” *Journal of Mathematical Imaging and Vision*, 32(2): 215–225, 2008. DOI: **10.1007/s10851-008-0097-y**.

**[R7]** Fredrik Kahl, Anders Heyden. “Using Conic Correspondences in Two Images to Estimate the Epipolar Geometry.” *Proceedings of ICCV*, 1998, pp. 761–766. DOI: **10.1109/ICCV.1998.710803**.

**[R8]** Ezio Malis, Manuel Vargas. *Deeper understanding of the homography decomposition for vision-based control*. INRIA Research Report RR-6303, 2007. HAL Id: **inria-00174036**.

**[R9]** Johannes L. Schönberger, Jan-Michael Frahm. “Structure-from-Motion Revisited.” *Proceedings of CVPR*, 2016, pp. 4104–4113. DOI: **10.1109/CVPR.2016.445**.

**[R10]** Fei Mai, Yeung Sam Hung, Graziano Chesi. “Projective Reconstruction of Ellipses from Multiple Images.” *Pattern Recognition*, 43(3): 545–556, 2010. DOI: **10.1016/j.patcog.2009.07.003**.
