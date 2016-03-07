本文档用于介绍如何使用XMind API来用程序操作XMind脑图

# 介绍

org.xmind.core包提供了XMind几乎所有的核心接口（创建、操作、保存脑图）

- org.xmind.core.IWorkbook - 代表一个脑图实例，可能包含一个或多个工作簿(sheet，类似于execl的sheet，以下统一翻译为工作簿)和格式（图片、附件和其它文件内容等）信息
- org.xmind.core.ISheet - 代表一个工作薄。每个工作簿都有中心主题
- org.xmind.core.ITopic