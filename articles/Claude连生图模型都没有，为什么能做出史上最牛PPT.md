---
title: "Claude连生图模型都没有，为什么能做出史上最牛PPT"
slug: "how-claude-creates-powerpoint-slides"
date: "2026-12-02T13:02:13+08:00"
category: "文章正文"
author: "APPSO"
source_name: "36氪"
source_url: "https://mp.weixin.qq.com/s?__biz=MzI2NDk5NzA0Mw==&mid=2248912017&idx=3&sn=bca953e97611a999659813c4b80267ae&chksm=e853f265ae7eef644f7ded690c4b2335fe47d74072d77cb1e56d69d75ab1d6c3d05fda757a17&mpshare=1&scene=1&srcid=1202C6oKCogSlt4x4zws6MZF&sharer_shareinfo=8df53bdf0828721c509d2c7dd1716d5c&sharer_shareinfo_first=8df53bdf0828721c509d2c7dd1716d5c"
---


![](https://mmbiz.qpic.cn/mmbiz_jpg/o02wSnKAPeGey8EOetiahogG8nicfBGQBiaOZRlpmRpvtfia1OAhdsOR3Y9vGrujEUxXR6Gx8ejDZDjCQod3L5uv5JBzsJPd8FU58lHVAfrfOoU/640?wx_fmt=webp&from=appmsg#imgIndex=0)

![](https://mmbiz.qpic.cn/mmbiz_png/QicyPhNHD5vagBvpJSWBnNYW2D0Lereibp3GVwr7pAWURUC5MH7xdLsTMSsaiayEzicByDcKTBHnpsGXGoTVQQ5Iyw/640?wx_fmt=png&from=appmsg#imgIndex=3)

Vibe Coding的终点，是代码生成一切。

![](https://mmbiz.qpic.cn/mmbiz_png/QDFNHs0vUhrvC75JRXlG0rM2iat53EoZMsodUxkMSYWXNSIFUEeuo2I89A9ibZcCic1oNlHEWLAxeWpFZgeic0wdtg/640?wx_fmt=png&from=appmsg#imgIndex=6)

![](https://mmbiz.qpic.cn/mmbiz_png/QicyPhNHD5vagBvpJSWBnNYW2D0LereibplkrJOvk6R1Efiaq0NlWibAtLj0DDlMWGggbQ9KdrLibUvZbz91W4FNd7w/640?wx_fmt=png&from=appmsg#imgIndex=9)

**文丨** APPSO

**来源丨**APPSO（ID：appsolution）

**封面来源丨****I****C photo**

前几天，一份由Claude Opus 5.6做出来的交互式PPT在海外社交平台彻底刷屏，名字叫《The Last Boring Slide》（最后一份无聊的幻灯片）。

电影级运镜、丝滑的三维场景和创意转场，让不少网友直呼这可能是史上最牛的AI生成PPT。

然而，这份视觉表现力拉满的作品，并没有依赖专业图像或视频模型，背后靠的全是代码生成。

这也把一个老问题重新摆到了台面上：Anthropic做到今天这个体量，怎么连个像样的生图模型都不做？？

海外御三家里，隔壁OpenAI有ChatGPT Images，谷歌有Nano Banana，唯独A社一直留着这块显眼短板。

海外知名开发者Simon Willison以前也觉得这事儿挺致命，但最近他改口了，并在长文里抛出了一个反直觉的观点：

在很多场景下，AI通过代码生成的插画，已经比专业图像模型生成的图片更有用了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/o02wSnKAPeGbyaY1oVSjHZWcpQ5SictibI8y6MUOMAndg0I3kQaSanXx1rREclh4CAk3NTFBtz7z7qGwhPgHy65X9YpucSxTWwickT2DGgRx5c/640?wx_fmt=png&from=appmsg#imgIndex=12)

以前我们给AI分类，逻辑很简单。

语言模型生成文案，图像模型生成图片，视频模型生成视频，各干各的。但现在，当语言模型的编程能力点满之后，这道楚河汉界越来越模糊了。

那么问题来了，如果代码能生成越来越多的视觉和交互内容，各模态的专用模型，地位还会像过去那样稳固吗？

![](https://mmbiz.qpic.cn/mmbiz_png/QicyPhNHD5vYs92nHCpdbueQF7gdhICh6n4bg74ZZBRll6JriaDqWuAUKCORW2pdPf2yVUIWtCJ5r1TYvaDtK5CA/640?wx_fmt=png&from=appmsg#imgIndex=13)

## 几MB的程序，凭什么造出一个世界？

最近，海外开发者社区里各种AI生成的HTML 3D小游戏扎堆爆发，一次次刷新大家对语言模型审美的认知。

刷这些游戏时，我一直有个疑惑。一个只有几MB的文件，怎么装下森林、河流、天空、统一画风的建筑，还能让角色满地图乱跑？说白了，里面很多看起来像图片的东西，压根没有对应的图片文件。

今年10月，Simon Willison在iPhone上随手让Claude Opus 5.5用Three.js写了款叫《Tree Appreciator》的小游戏。

一次性直出，零迭代。

游戏里树木、草地、飞鸟、松鼠、远山一应俱全，玩家能旋转视角找两棵树的不同。更有意思的是，两棵树用同一个随机种子生成，程序只微调了几个参数，就撑起了核心玩法。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/o02wSnKAPeGtW3iaVgMDJP0BbmYWMBvX2OSL4dFlJxwbJibF40CHvwamoWyUFSoTGBKX2C3RjlsVSszTw3WkibIsQc4h1Fk2OvTiaDMMn4MNeGY/640?wx_fmt=png&from=appmsg#imgIndex=14)

这背后是一项存在了几十年的老技术，叫做Procedural Generation（程序化生成）。

简单理解就是，要造一片一万棵树的森林，AI不用傻乎乎画一万张图，只需要写一个函数，定好树干怎么长、树枝怎么分叉、树叶怎么排布，再调参数，计算机瞬间就能刷出一万棵不重样的树。

同理，木纹和砖墙用Canvas画，水面波纹、火焰和金属反光靠Shader实时算。

纯代码造视觉奇观这事儿，开发者社区早就验证过。早在2007年，德国数字艺术团队Farbrausch就用区区177KB的可执行程序，跑出了一部包含复杂建筑、运镜和特效的3D动画《fr-041: debris.》。

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/o02wSnKAPeHsv6Uq62PzialDUwXwnTdcO7CJNoaribmtWMbd9LUhNRCqxm0MkFYptEQZnATtTwoS9yBTZn638bBELEjibS68N1Zx8jpt67v1kI/640?wx_fmt=gif&from=appmsg#imgIndex=15)

到了今天，AI已经把这种纯代码生成推向了极致。今年7月出圈的《Claude-of-Duty》就是典型例子。

作者Matt Shumer用Claude Opus 5搭了一套多Agent循环，没导入任何外部模型、贴图和音频文件，光靠5.5万行纯代码实时程序化生成，就在浏览器里搓出了一个带动态光影、空间音效和物理系统的可玩3D射击Demo。

![](https://mmbiz.qpic.cn/mmbiz_png/o02wSnKAPeEctapSGEwIVIdpN4KAWe5t3WKOav1B3Ma4sw1ibaEgQodJVialG5pvsCxSpXSiclNLoC4pb7qnKLdgdQp7BmoKTqjzX58xJnk3D0/640?wx_fmt=png&from=appmsg#imgIndex=16)

![](https://mmbiz.qpic.cn/mmbiz_png/o02wSnKAPeGpy3scx4eqzmBbupG3tNdIlMcjxT7dWdj6ENAIjw9wePx3G6LV4OhCobc9JT2mY4ib30lmemN13YXVicibgV4ibicPNficZfEXjQVUI/640?wx_fmt=png&from=appmsg#imgIndex=17)

游戏截图

往深了想，代码能生成几乎所有数字内容，是因为在计算机世界里，一切模态的本质都是数学和逻辑。

图像是像素坐标和色彩数值的排列，声音是声波频率与振幅的函数，动画是画面随时间演变的规则，3D世界则是几何结构、光照方程与物理碰撞的集合。在理论上，只要能用规则描述的东西，就能写成代码。

这对应到计算机科学里，就是柯尔莫哥洛夫复杂度（Kolmogorov Complexity），即用能生成某个对象的最短程序长度，来衡量它的信息复杂度。

一张4096×4096的分形图案，直接存未压缩的RGB像素得占5000多万字节，但描述它生成规律的代码可能就几十行。

一旦AI看懂规律并用代码精准表达，情况就不一样了。语言模型消耗的Token数量，和它最终创造的内容规模，在一定程度上实现了解耦。

模型只负责动脑子，理解需求、定好规则，剩下的执行工作全交给计算机，直接渲染成图像、声音、动画甚至完整的3D世界。

![](https://mmbiz.qpic.cn/mmbiz_png/QicyPhNHD5vYs92nHCpdbueQF7gdhICh6MebCYnvZdvTDPbOUA7ibvzc0o3YBuC9FURHiaKksE5qUFLohPK7nDqRQ/640?wx_fmt=png&from=appmsg#imgIndex=18)

## 当AI代码生成一切，专业图像模型还重要吗？

既然代码原理上能生成一切，以前大家为什么还得靠专业图像模型？

原因很现实，以前AI写出来的视觉代码实在太丑了。但过去两年，Simon Willison的一个小实验见证了大模型在编程和审美上的同步进化。每当新旗舰模型发布，他都会让AI用SVG代码画一只骑自行车的鹈鹕。

从最初的抽象派鬼画符，到如今画风在线的精致插画，这只鹈鹕成了观察大模型视觉理解与代码能力的风向标。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/o02wSnKAPeHEWmVJ0icWlNE3ibiaIGDPkbzx186XnWOibib5dRGZWqZYgV0wicbcuEWPCFJBU1THet34atwfQLHXCqXVjdArYOvyMWdw3Rwr9c9DY/640?wx_fmt=png&from=appmsg#imgIndex=19)

构图、配色、光影和空间感都需要极强的视觉理解力，编程恰好成了把审美判断落地的画笔。哪怕没有原生画图能力，只要模型够聪明、代码够溜，一样能做出惊艳的视觉作品。

跨过画得像的门槛后，代码生成在实用性上的优势就开始显现。

最近，Simon Willison让Gemini 4 Neon用代码做了张上世纪70年代复古风的鸮鹦鹉保护海报。改了几轮后，海报不仅插画精致、排版复古，还自己检索塞进了真实的种群恢复数据。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/o02wSnKAPeEHNpS0FWX7kmlqiaia5nI8kxcWibKIMLSamQcT5q7AHnjYVJhaGGnzVtwmqp2xzJXsWGYvGCgmBZKb7KJgx3B99lnYlWsLpC8QSA/640?wx_fmt=png&from=appmsg#imgIndex=20)

和专业图像模型吐出一张改不动的像素图不同，这份海报里的字、线条和配色，都能随时改代码调整，甚至拖进Adobe Illustrator精修。

但可编辑性只是最表层的优势。

举个例子，让AI画100个大小一致、间距相等、按10×10排列的圆，专业图像模型大概率会数错画歪，语言模型写个循环一秒精准交付。甲方突然要求换成10000个正方形，图像模型原地崩溃，代码模型改俩参数直接下班。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/o02wSnKAPeFw3brtIut4H071YBDfoRFvG6DFJZ7RAKs0RKnZAQjmrQf570y2Xm3l47uRo6Qhib6FNqGuBM7RibMZKY6unYq7CaMpWlaEHial9Y/640?wx_fmt=png&from=appmsg#imgIndex=21)

今年6月，顶级风投a16z发表文章《视觉AI的下一个前沿是代码》，把视觉生成分成两条路线，直接生成像素，或用代码生成视觉。

比如一张财报海报的柱状图，写在代码里就能直接绑定财务数据，锁死品牌颜色和排版规则，数据一变，海报就能自动更新。

而且画图变成写代码后，Coding Agent的能力就能直接复用。a16z给出了一套闭环，写代码、渲染出图、自己检查、再改代码。文字溢出或布局歪了，Agent看一眼就顺手修了。

更让人激动的是，代码彻底打破了传统内容载体的边界。前面提到的那份刷屏PPT《The Last Boring Slide》，大家嘴上叫它幻灯片，其实它压根就是个跑在浏览器里的网页程序。

![](https://mmbiz.qpic.cn/mmbiz_gif/o02wSnKAPeFQxt7ibp4S3uU6Blu9SZw30G5nria2YtoLCIsj2dJiaJliaxLibedF0EI0ic0oxGgmJLWYLQbBBaIxia0cibYsj5rLXKhNRV8BHzPOZ2g/640?wx_fmt=gif&from=appmsg#imgIndex=22)

而当内容本身变成可运行的程序，AI就能按需自由组合不同模态的能力。

这种降维打击正蔓延到教育和工业界。

今年被ICML 2026接收的《Code2Video》研究，就尝试让语言模型编写Manim代码生成教学视频。由于保留了数学公式、几何结构和动画逻辑，教师还可以修改代码、调整参数，重新生成所需的教学内容。

到了11月的《Parametric CAD Bench v3》榜单，Claude Opus 5.5看工程图纸建CAD模型的平均分达到84.66%，比上一代暴涨22.02个百分点。

专业图像模型画的机械零件图只能看个乐，参数化CAD文件却保留了精准几何结构和尺寸，验证完能直接制造。专业图像模型依然不可替代，只不过以后它们更可能被代码直接调用，融入通用语言模型的生产流程。

![](https://mmbiz.qpic.cn/mmbiz_png/QicyPhNHD5vYs92nHCpdbueQF7gdhICh69wicwdn3toUy1ib4ibVYZAHQXc4c9XqWjVkuIuz4WTgftXHEwpbIRia8KA/640?wx_fmt=png&from=appmsg#imgIndex=23)

## AI编程真正的想象空间，在编程之外

过去几年，AI公司想拓展模型能力边界，最直接的办法就是砸钱研发，针对不同领域训练专门的模型。

而随着编程能力增强，语言模型多出了一条新路径，不再事事从零学起，而是尝试通过写代码，调用人类积累了几十年的专业软件和计算工具。

2023年，普林斯顿大学推出基于Blender的程序化世界生成系统Infinigen，能生成逼真的地形、动植物和自然场景。语言模型不用从零学光影渲染，直接调用现成的树木生成程序、光线追踪引擎和材质系统就能出大片。

![](https://mmbiz.qpic.cn/mmbiz_gif/o02wSnKAPeGGIw5FSJzftFk5FGZVazLoHQgjJoqB843WcgEicsuMWFlNXgcoyHhOLvGROrFjCmT5ctAoiaE1X04IOPJOPQX3UV5xcVRFHK7icw/640?wx_fmt=gif&from=appmsg#imgIndex=24)

顺着这个逻辑，浏览器、游戏引擎、数据库、数学软件、物理模拟器和CAD系统，这些全人类攒了几十年的工程结晶，合起来就是一个庞大的专业能力库。

而编程，就是AI接入这个能力库的万能接口。

对于大模型厂商来说，把通用模型的编程能力拉满，就能顺带点亮画图、动画、游戏和工程设计等一系列技能。今年4月Anthropic推出的Claude Design就是例子，它能直接套用企业现成的Design System，批量产出视觉设计、交互原型和演示文稿。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/o02wSnKAPeFpxe46xEVWghez9srmu0BD3X48VUulLez2icrbib8Qib3TP2wp8dBaDjFS3tCOGA8GPFnzlp43BK4bYXn07YoytJWHLZOrc69eFw/640?wx_fmt=png&from=appmsg#imgIndex=25)

Simon Willison在博客文末也提到了强化学习大师Richard Sutton在2019年提出的苦涩的教训（Bitter Lesson）。长期来看，能吃透算力的通用方法，终究会胜过靠人工精心设计的领域专用方法。

试想一下，一个Agent今天搓了数据可视化工具，明天搓了自动排版器，后天搓了3D场景生成器，只要这些工具能被存下来反复验证调用，就算底层模型参数不变，整个系统的战斗力也会像滚雪球一样越滚越大。

编程由此成为一种相当特殊的能力，它能帮AI调用其他能力、组合不同能力，甚至创造新能力。

今天，一只骑自行车的鹈鹕可以是一段SVG代码，一份PPT可以是三维交互程序，一片森林可以是几MB的HTML游戏。

随着编程能力不断增强，人类过去几十年积累的软件和算法，都有机会成为通用人工智能可调用的能力。如此看来，今天AI公司争相投入重金提升模型的编程能力，争夺的可能远远不止AI Coding这个市场。
