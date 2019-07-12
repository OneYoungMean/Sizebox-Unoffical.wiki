## 写在开头
因为个人的意愿，决定放下sizebox那一套很古老的运动系统，采用IK和动画混合树来完成所有的工作。  
这意味着，我需要写一下我目前踩上的坑。  
这个坑可能有大又深，好在即使我跳下去嗝屁了，我还可以沿用老的运动系统，假装把坑盖上（笑）。  
好了，不说了，开始正题。  
# Final IK 爬坑准备
首先还是老习惯，准备一下需要的知识与链接。  
国内相关链接比较少，这一部分等下再补充。  

# Aim IK 

## 说明
这是一个用来瞄准目标的IK，你可以设定一个目标，让关节末端始终朝向该目标，一般用来做头部朝向（？）
> a、在模型头节点处添加Aim空物体并reset  
> b、给模型添加Aim IK组件，并填上Aim Transform及根脊椎到头的4节关节（可以设置权重）  
> c、创建目标target（空物体）于脸的正前方  
> d、在模型上添加空物体Pin，位置与target一致  
> e、给target添加Aim Boxing脚本，参数为模型对象及pin  
> f、运行后移动target，模型的脸带动上半身的身体并始终朝向target  

## 参数与方法
> FixTransform - 用来使得计算更加准确,防止末端骨骼出现颤动  
> target - 目标变换。如果已分配，则解算器IKPosition将自动设置为目标的位置。   
> poleTarget - 如果已分配，将自动将polePosition设置为此Transform的位置。IKSolverAim.polePosition使Aim Transform的另一个轴（poleAxis）朝向IKSolverAim.polePosition。  

> axis - 要将目标指向IKPosition的Aim Transform的局部轴。例如，如果枪的蓝色（z）轴指向它的枪管，则需要将轴设置为（0,0,1）。  
> poleAxis - 您希望保持面向IKSolverAim.polePosition的Aim Transform的局部轴  
> 权重 - 用于平滑地混合IK效果的求解器权重  
> poleWeight - 保持AimTransform的poleAxis朝向polePosition的权重。  
> 公差 - 距离最后到达角度的最小偏移量。如果与先前达到的角度的差异小于容差，则将停止求解。如果容差为零，将迭代直到maxIterations。  
> maxIterations - 每帧最大迭代次数。如果tolerance为0，则将一直迭代直到maxIterations  
> clampWeight - 解算器的旋转。0是自由旋转，1是完全钳位到零效果  
> clampSmoothing - 用于夹紧的正弦平滑迭代次数，使其更平滑。  
> use rotation limit - 限制转动范围?  
> 骨骼 - 解算器用于将目标变换定向到目标的骨骼。所有骨骼都需要是Aim Transform的直接父节点，并按降序排序。您可以跳过层次结构中的骨骼，也可以包含Aim Transform本身。骨骼层次结构不能分支，这意味着您无法从双手分配骨骼。骨骼重量决定了弯曲层次结构的强度   
介绍完毕，下面说明每个场景的使用案例。
### Aim Boxing 
Dummy上只有一个Aim IK的类，属于中规中矩的那种，然后有一个aim target,实际上就是给aimIK赋值,中规中矩的一个场景
### Aim Controller
中规中矩的场景x2,只有aimIK
### Aim Swing
有一个比较特别的目标控制,里面有这么一句话:  

`ik.solver.axis = ik.solver.transform.InverseTransformVector(ik.transform.rotation * animatedSwingDirection);`
### weapon IK
这个场景展示了如何通过6个静态目标姿势和AimIK实现360度瞄准自由度。  
基于从角色朝向目标的方向，目标姿势（向前，向左，向后，向右，向上，向下）交叉褪色。  

# Biped IK`
一个简化版本的FBBIK,用来完成你不想投入太多消耗但是又想赋予人形IK的行为.

# CCD IK
关节IK,用于计算各种三段式关节的运动.比如手不带手指,脚不带脚趾等等.

# FABR IK
最简单的反向动力学IK之一，可以设定链状物体,可以沿着骨骼一路往上计算上去.

# FABRIK Root
将FABRIK 链接到一起所产生的复杂效益所需的IK,用于计算多个链作用在同一个节点时链与链之间的相互影响.

# Full Body Biped IK
划重点,必考题,这就是final ik的精华,用于求解全身骨骼IK的代码.
为了能够区分描述,这里我将他们分成多个小目标描述  
### Amplifier
这个场景可以通过一个脚本来放大(缩小,或者负数)关节的晃动幅度.  

### Body Tilt
可以四处走动,转弯可以通过脚本调整倾斜度.

### Bomb
一个可以在模拟爆炸的布娃娃系统,用的找的时候再说吧

### 
## Limb IK
专注于求解三段肢体（腿，手，等等）的IK。

## LookAt IK
旋转一组骨骼以面向目标

## Trigonometric IK
三角IK ，不明

## Interaction System
交互体统，需要Full Body Biped IK和其他，正合我意

## Grounder
Grounder是一种自动垂直脚放置和对齐校正

## Rotation Limits
用于限制IK关节的范围，避免出现脖子180°的问题

## Extending Final IK
扩展组件，大后期再看吧