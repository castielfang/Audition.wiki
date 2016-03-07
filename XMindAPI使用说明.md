本文档用于介绍如何使用XMind API来用程序操作XMind脑图

# 介绍

org.xmind.core包提供了XMind几乎所有的核心接口（创建、操作、保存脑图）

- org.xmind.core.IWorkbook - 代表一个脑图实例，可能包含一个或多个工作簿(sheet，类似于execl的sheet，以下统一翻译为工作簿)和格式（图片、附件和其它文件内容等）信息
- org.xmind.core.ISheet - 代表一个工作薄。每个工作簿都有根主题（RootTopic）
- org.xmind.core.ITopic - 代表工作簿中的一个主题。主题只有一个父主题（根主题没有父主题），大部分情况下可能有任意个子主题。除主要几口外，有一些其他接口用于特殊用途，其中一部分如下：
 - org.xmind.core.IRelationship - 代表两个主题之间的关系
 - org.xmind.core.IControlPoint - 代表设置曲线关系点
 - org.xmind.core.IBoundary – 相邻主题分组
 - org.xmind.core.ISummary - 类似于边界，但是和主题相连接
 - org.xmind.core.IImage - 和主题相关的图片信息
 