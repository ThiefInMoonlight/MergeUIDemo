# MergeUI 图文合批方案

[TOC]

## 前言

特别感谢相关思路：https://zhuanlan.zhihu.com/p/25670078





## 方案说明

ui的 Draw Call 过高会带来严重的性能压力，对于部分场景 同一个ui会创建多个实例，由于文本无法合批等多种原因会导致draw call的直线上升。

让image和text进行合批的思路大致为，通过一个trick让图片和文本强行合批，再通过材质和特定的uv通道来获取到正确的颜色。通过减少draw call，来提高相关性能。

## 方案详解

### 为什么可以合批

常规的ui优化方式，通常是针对图片的优化，采用图集或者打入一张sprite大图，这样可以让图片进行合批操作，但是文本仍然无法合批。

我们知道合批的大前提是材质和图片是一致的，通过观察Profiler窗口的ui栏，我们可以发现文本和图片无法合批的原因是 DifferentTexture。

![](ReadmeImg\UI_Cannot_Batch.png)

观察 Image 和 Text的代码我们可以知道，Image的 mainTexture主要会指向 本身的图片(图集) ，Text 的mainTexture 主要会指向字体的材质图片。

Graphic.cs文件的mainTexture的注释很清晰的说明了 mainTexture 会影响合批的结果。

![](ReadmeImg\Graphic_mainTexture.png)

基于以上的信息，如果我们可以把目标图片的材质使用同一个，并把mainTexture指向同一个，通过这个trick来使unity认为这些图片文本都是满足合批条件的，同一材质，同一图片。最后的到的结果也是正确的

### 如何获取到正确的颜色

如果只是简单的为图片和文本添加相同的材质，显示的结果并不正确。如果为text和image添加 Default UI Material，那么所有的都会变成一片白色（😀）。

观察ugui代码，可以发现在尝试添加顶点的时候，会把uv信息一同加入。uv0通道会被赋值图片文本的正确的uv信息，而其他的uv通道，都被赋值0值，意味着其余的通道是没有使用的，也就有了可以操作的空间。

![](ReadmeImg\VertexHelper_AddVert.png)

对于Text在生成mesh后，对 uv1 通道 赋值(1,0), 而Image 赋值 (0,1)。在材质中做一个简单的运算，使用uv0通道分别去获取两张图片的值，然后分别乘以uv1的x 和 y的值，最后相加，就可以得到正确的值。
$$
Value = Font*uv0*uv1.x + Image*uv0*uv1.y
$$

### 使用方式

提供纯 ui 版本 和 3d ui版本。

MergeImage 和 MergeText组件直接继承自Image和Text组件，主要的修改为自定义uv1通道，对于mesh的生成没有修改，也就是说不用担心mesh的生成正确。

在使用的时候，需要保证材质的图片变量是正确赋值的。对于未勾选IncludeInBuild的图集，运行时需要自行实现unity加载图集的接口。在尝试加载目标图集时，会自动加载对应的材质并赋值对应的变量。

对于3d版本，MergeUIRender组件会把节点下的所有MergeImage和MergeText合并成一个大mesh,在prefab制作流程时，会自动将所有的MergeUI按照hierarchy顺序排序保存，运行时会根据这个保存数据来进行合并mesh，保证整体的结果正确。同时也提供了动态添加节点进行合并队列的接口，以插入排序放进队列，但是并不推荐这么做，建议还是在相对固定的ui结构上使用。

![](ReadmeImg\MergeUI_3dOrder.png)

### 结果

使用一个uiprefab制作3个不同的版本，使用3000个prefab在场景内一直变换位置开启关闭。

![](ReadmeImg\test_model.png)

MergeUI 3d: 通过两个srpBatch绘制

![](ReadmeImg\result_merge_3d.png)

MergeUI UI: 通过4个dc绘制

![](ReadmeImg\result_merge_ui.png)

NormalUI：通过85个dc绘制

![](ReadmeImg\result_normal_ui.png)





ui mesh的计算时间并没有减少，总体仍是复用了ui的框架，但是gpu绘制的时间得到了优化，对整体性能是有较大意义的。

### 优化项

唯一的缺点在于，图片必须在固定的图集内，才能够正确的取到uv，如果出现更多的图片和文本，可以将uv1的z、w通道用上，当然这样可能会带来一个更大的cpu开销。