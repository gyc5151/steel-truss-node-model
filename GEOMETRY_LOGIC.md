# 双角钢钢屋架节点参数化几何逻辑

## 1. 全局坐标与基准

- 桁架中心平面：`Z = 0`
- 节点板厚度：`tg`
- 节点板两侧表面：
  - 正面：`Z = +tg/2`
  - 背面：`Z = -tg/2`
- 所有杆件理论工作点：`WP = (Xwp, Ywp, 0)`
- 所有杆件必须优先以“形心线”对齐，而不是以角钢外轮廓或几何中心对齐。

## 2. 杆件局部坐标

对任意杆件 `i`，轴线方向角为 `theta_i`：

```text
u_i = (cos(theta_i), sin(theta_i), 0)       # 杆件形心线方向
n_i = (-sin(theta_i), cos(theta_i), 0)      # 杆件平面内法向
w   = (0, 0, 1)                            # 节点板厚度方向
```

杆件形心线：

```text
C_i(s) = WP + s * u_i
```

## 3. 双角钢空间偏移

角钢参数：

```text
b        = 角钢连接肢宽度
t        = 角钢厚度
z0       = 形心到肢背距离
eta      = 肢尖方向，+1 或 -1
sigma    = 节点板两侧，+1 或 -1
```

节点板一侧角钢贴板肢中心：

```text
P_back_leg = C_i(s)
           + eta * (b/2 - z0) * n_i
           + sigma * (tg/2 + t/2) * w
```

节点板一侧角钢外伸肢中心：

```text
P_out_leg = C_i(s)
          + eta * (b - t/2 - z0) * n_i
          + sigma * (tg/2 + b/2) * w
```

这组公式保证：角钢组合后的形心线与 `C_i(s)` 重合，节点板仍严格位于 `Z=0`。

## 4. 腹杆端部退让与裁剪

腹杆不得以实体外轮廓顶到弦杆。先求弦杆边界控制平面：

```text
Plane_chord: (X - P_edge) · n_chord = 0
```

腹杆形心线与该平面的交点参数：

```text
s_hit = ((P_edge - WP) · n_chord) / (u_web · n_chord)
```

腹杆端部沿自身轴线退让：

```text
s_trim = s_hit - (a + e_web) / |u_web · n_chord|
P_trim = WP + s_trim * u_web
```

其中：

- `a` 为构造间隙，静力/间接动力默认 `20mm`
- 直接承受动力荷载建议从严取 `50mm`
- `e_web` 为腹杆角钢外轮廓相对形心线的最大投影余量

本模型当前采用附加的平面内实体间隙校核：把每个角钢肢投影到节点板中心平面 `X-Y`，对不同杆件的矩形投影逐对求最小距离。构造间隙 `a` 按这个最小实体净距判断，而不是只按轴线退让距离判断。斜腹杆与中间腹杆的端部退让还需满足：

```text
s_web >= (b_web + a) / (2 * sin(|90deg - theta_web| / 2))
```

这样可以避免斜腹杆和中间十字腹杆在节点板平面内相交。

腹杆与弦杆夹角较小时，还要由腹杆-弦杆净距控制退让：

```text
s_web >= (b_web/2 + b_chord/2 + a) / sin(theta_web_chord)
```

其中 `theta_web_chord` 取腹杆轴线与相邻弦杆轴线的锐角。这个控制项用于防止屋面坡角和腹杆角度改变后，腹杆端部重新侵入弦杆角钢实体。

斜腹杆采用 T 形双角钢：同一根斜杆的两侧角钢同向，中间按构造设置填板，不能做成一正一反。只有中间腹杆采用十字形双角钢：两根 L 角钢分别位于对角象限，沿杆轴看是一根右上 L、一根左下 L，形成课件中十字形双角钢截面。它不是所有腹杆都一正一反，也不是把中间腹杆做成正交轴对称或 Z 字形。

十字形腹杆的关键不是把所有填板叠在一个截面，而是沿杆长分段出现不同截面：

```text
... 横向填板截面 -> 空段 -> 竖向填板截面 -> 空段 -> 节点板截面 -> 空段 -> 横向填板截面 ...
```

因此底视校核必须能分别切出三类截面：

- 横填板截面：红色横向填板位于两根 L 角钢中间槽内，厚度等于节点板厚度。
- 竖填板截面：红色竖向填板位于同一中间槽内，厚度等于节点板厚度。
- 节点板截面：节点板占用中间槽，不与横/竖填板在同一杆长截面叠加。

两根 L 角钢的内角必须朝向中间槽；中间槽用于节点板和填板。错开的与填板相接的是角钢肢背宽面，不是肢尖窄边。

课件与教材中的填板要求是：T 形双角钢填板比角钢肢宽伸出 10~15mm 以便焊接；十字形截面填板相应缩进，并横竖交错放置。模型中十字腹杆的平面净距按其真实外包宽度 `b_cross` 控制，而不是按普通 T 形腹杆宽度 `b_web` 简化：

```text
s_web >= (b_web/2 + b_cross/2 + a) / (2 * sin(|90deg - theta_web| / 2))
```

这样屋面坡角、腹杆角度或间隙变化时，斜腹杆不会重新侵入中间十字腹杆。

模型自检还必须验证填板的连接作用，而不是只数填板数量。十字形腹杆的底视关系按用户底视示意与课件截面处理：两根 L 角钢处于右上/左下对角象限，垂直节点板填板作为一正一反的构造轴；横向填板与竖向填板沿杆长交替布置，并避开节点板所在截面。

填板间距按 GB 50017-2017 第 7.2.6 条控制：压杆两个侧向固定点之间的填板数不得少于两个；填板间距压杆取不大于 `40i`，拉杆取不大于 `80i`。十字形双角钢按一个角钢绕最小轴的回转半径控制。当前模型按压杆从严取 `40i`，并把每段填板间距纳入自检。

焊缝不能用一条任意漂浮线表示。每条角焊缝的根部应落在节点板表面与角钢贴板肢边界的交线附近；在模型中用三角形截面表示时，焊缝中心线距贴板肢边缘取约 `hf/2`，并逐条反算到目标角钢的贴板肢边界。

“十字填板错开”只允许改变填板沿杆件长度方向的交错位置，不能把整根中间腹杆截面从工作线侧移。腹杆形心线仍必须与弦杆、斜腹杆工作线在节点处汇交。

```text
all fillers: thickness == gusset_thickness
filler span: angle_leg_width - 2 * (10~15mm inset) for cross-shaped section
horizontal filler section: local Y span, local Z thickness
vertical filler section: local Z span, local Y thickness
gusset section: gusset occupies the same middle slot, but at a different longitudinal cut
pattern along member length: horizontal, vertical, gusset/node, horizontal, vertical...
spacing: l_fill <= 40 * i_min for compression member, <= 80 * i_min for tension member
```

焊缝自检分两层：一是 `Z` 向根部贴节点板面；二是焊缝投影必须落在对应杆件的贴板肢范围内。弦杆与节点板边焊缝取弦杆轴线/节点板插入边附近，不再按角钢肢中部偏移。

## 5. 腹杆 45° 时的端头切口角

端头切口通常取为与被避让弦杆边界平行，因此切口线方向为 `u_chord`。

腹杆轴线与切口线夹角：

```text
alpha_cut = |theta_web - theta_chord|
```

如果腹杆倾角 `theta_web = 45°`，下弦或水平弦杆 `theta_chord = 0°`：

```text
alpha_cut = 45°
```

如果上弦坡角为 `theta_chord = 5.7°`：

```text
alpha_cut = |45° - 5.7°| = 39.3°
```

加工图中也可用切口法线角表示：

```text
alpha_normal = 90° - alpha_cut
```

## 6. 节点板外廓

本交互模型按课堂构造图采用便于加工的矩形节点板加四角倒角，不再自动生成复杂包络多边形。节点板尺寸仍由构造控制，但外轮廓只做矩形切脚：

```text
plate_local = rectangle(Lg, Hg)
corner_chamfer = 20mm x 20mm
extrude thickness tg along Z
```

如需深化出图，可在矩形板内用各杆件退让端点和焊缝长度校核有效布置区：

```text
for each member:
  take P_trim
  verify P_trim and weld segment fall inside rectangle
  keep 10~15mm edge allowance where weld access is required
  reject parameter sets that push weld/member ends outside plate
```

上弦一般节点的节点板随上弦坡度整体旋转；上弦拼接节点按屋脊处左右弦杆折角处理，节点板保持居中并与双角钢间隙/贴合面一致。上弦杆在屋脊处断开留安装缝，但拼接角钢必须是连续折角件：与上弦角钢同向布置，作为较小完整 L 形角钢嵌入上弦大 L 形角钢内凹槽；侧面关系应表现为“大角钢包小角钢”，不能反扣，也不能画成脱离上弦或在屋脊处断开的外贴构件。

## 7. Python 伪代码

```python
import math
from dataclasses import dataclass

@dataclass
class AngleSection:
    b: float
    t: float
    z0: float

def vec(x, y, z=0.0):
    return (x, y, z)

def add(a, b):
    return tuple(x + y for x, y in zip(a, b))

def mul(a, s):
    return tuple(x * s for x in a)

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def member_frame(theta):
    u = vec(math.cos(theta), math.sin(theta), 0)
    n = vec(-math.sin(theta), math.cos(theta), 0)
    w = vec(0, 0, 1)
    return u, n, w

def angle_boxes(work_point, theta, length, section, gusset_t, toe):
    u, n, w = member_frame(theta)
    b, t, z0 = section.b, section.t, section.z0
    boxes = []
    for sigma in (-1, 1):
        z_back = sigma * (gusset_t / 2 + t / 2)
        z_out = sigma * (gusset_t / 2 + b / 2)
        back_center = add(work_point, add(mul(n, toe * (b / 2 - z0)), mul(w, z_back)))
        out_center = add(work_point, add(mul(n, toe * (b - t / 2 - z0)), mul(w, z_out)))
        boxes.append(("back_leg", back_center, (length, b, t)))
        boxes.append(("out_leg", out_center, (length, t, b)))
    return boxes

def trim_web_to_chord(work_point, u_web, p_edge, n_chord, clearance, envelope):
    denom = dot(u_web, n_chord)
    if abs(denom) < 1e-9:
        raise ValueError("web axis is parallel to trim plane")
    s_hit = dot(tuple(p - w for p, w in zip(p_edge, work_point)), n_chord) / denom
    s_trim = s_hit - (clearance + envelope) / abs(denom)
    return add(work_point, mul(u_web, s_trim))
```

## 8. Tekla API 伪代码

```csharp
// 1. Work point and member frames
Point wp = new Point(Xwp, Ywp, 0);
Vector u = new Vector(Math.Cos(theta), Math.Sin(theta), 0);
Vector n = new Vector(-Math.Sin(theta), Math.Cos(theta), 0);
Vector w = new Vector(0, 0, 1);

// 2. Place double angles by centroid line
double zSurface = gussetThickness / 2.0;
double vBack = toe * (legWidth / 2.0 - centroidToBack);
double zBack = side * (zSurface + angleThickness / 2.0);

Point insert = wp + vBack * n + zBack * w;
Beam angleBackLeg = new Beam();
angleBackLeg.StartPoint = insert - length / 2.0 * u;
angleBackLeg.EndPoint   = insert + length / 2.0 * u;
angleBackLeg.Profile.ProfileString = "PL" + angleThickness + "*" + legWidth;
angleBackLeg.Insert();

// 3. Gusset plate is always centered on Z=0
ContourPlate gusset = new ContourPlate();
gusset.Profile.ProfileString = "PL" + gussetThickness;
// Add polygon points computed from trimmed member endpoints
gusset.Insert();
```
