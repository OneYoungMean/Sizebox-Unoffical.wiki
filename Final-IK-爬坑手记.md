## 写在开头
因为个人的意愿，决定放下sizebox那一套很古老的运动系统，采用IK和动画混合树来完成所有的工作。  
这意味着，我需要写一下我目前踩上的坑。  
这个坑可能有大又深，好在即使我跳下去嗝屁了，我还可以沿用老的运动系统，假装把坑盖上（笑）。  
好了，不说了，开始正题。  
# Final IK 爬坑准备
首先还是老习惯，准备一下需要的知识与链接。  
国内相关链接比较少，这一部分等下再补充。  

## Aim IK 

>说明： 这是一个用来瞄准目标的IK，你可以设定一个目标，让关节末端始终朝向该目标，一般用来做头部朝向（？）
> a、在模型头节点处添加Aim空物体并reset  
> b、给模型添加Aim IK组件，并填上Aim Transform及根脊椎到头的4节关节（可以设置权重）  
> c、创建目标target（空物体）于脸的正前方  
> d、在模型上添加空物体Pin，位置与target一致  
> e、给target添加Aim Boxing脚本，参数为模型对象及pin  
> f、运行后移动target，模型的脸带动上半身的身体并始终朝向target  

介绍完毕，下面说明每个场景的使用案例。
### Aim Boxing 
Dummy上只有一个Aim IK的类，属于中规中矩的那种，然后有一个aim target

## Biped IK
unityIK的强化版本，考虑到知识的缺乏，我应该先看一下unity 的IK  

## CCD IK
最简单的反向动力学IK之一，可以设定链子，树之类的

## FABR IK
跟CCD IK 一样的系统

## FABRIK Root
将FABRIK 链接到一起所产生的复杂效益所需的IK

## Full Body Biped IK
biped IK 加强版，用于求解全身部分的问题。  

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