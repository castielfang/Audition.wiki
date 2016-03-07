本文档用于介绍如何使用XMind API来用程序操作XMind脑图

# 介绍

org.xmind.core包提供了XMind几乎所有的核心接口（创建、操作、保存脑图），具体如下：
- org.xmind.core.IWorkbook - 代表一个脑图实例，可能包含一个或多个工作簿(sheet，类似于execl的sheet，以下统一翻译为工作簿)和格式（图片、附件和其它文件内容等）信息
- org.xmind.core.ISheet - 代表一个工作薄。每个工作簿都有根主题（RootTopic）
- org.xmind.core.ITopic - 代表工作簿中的一个主题。主题只有一个父主题（根主题没有父主题），大部分情况下可能有任意个子主题。除主要几口外，有一些其他接口用于特殊用途，其中一部分如下：
 - org.xmind.core.IRelationship - 代表两个主题之间的关系
 - org.xmind.core.IControlPoint - 代表设置曲线关系点
 - org.xmind.core.IBoundary – 相邻主题分组
 - org.xmind.core.ISummary - 类似于边界，但是和主题相连接
 - org.xmind.core.IImage - 和主题相关的图片信息
 - org.xmind.core.INumbering – 主题和子主题之间的编号关系
 - org.xmind.core.ITopicExtension – 主题的自定义扩展
 - org.xmind.core.IWorkBookBuilder - 创建或打开脑图实例(workbook)
 - org.xmind.core.style.IStyleSheet – 样式容器，包含脑图实例（workbook）所有用到的样式
 - org.xmind.core.style.IStyle – 对象（包含主题、工作簿和关系等）的具体样式信息
 - org.xmind.core.event.ICoreEventSource – 事件监听源
 - org.xmind.core.event.ICoreEventSupport – 解除事件监听机制
 - org.xmind.core.IManifest – 控制XMind文件添加的附件清单
 - org.xmind.core.marker.IMarkerSheet - 所有标记组
 - org.xmind.core.marker.IMarker - 主题上标记的小图标信息
 - org.xmind.core.marker.IMarkerRef - 参考标记
 - org.xmind.core.marker.IMarkerResource - 标记的小图标来源
其它还包含的一些常用基础类信息
- org.xmind.core.Core – 通用事件定义，以及通过静态方法来批量实例化接口
- org.xmind.core.util.Point – 用于设置独立节点的坐标信息
- org.xmind.ui.style.Styles – 包含所有属性和值的样式定义

# 脑图实例（Workbooks）

## 获取一个脑图

通过IWorkbookBuilder中的方法可以新建或者打开已有的脑图（workbooks），
逻辑如下：
```
//新建一个脑图
String Workbook = “C:`*`path`*`to`*`newWorkbook.xmind“;
//打开一个已有的脑图
String oldWorkbook = “C:`*`path`*`to`*`oldWorkbook.xmind“;

IWorkbookBuilder builder = Core.getWorkbookBuilder();
IWorkbook Workbook = builder.createWorkbook(newWorkbookPath);
IWorkbook oldWorkbook = builder.loadFromPath(oldWworkbookPath);
```

## 保存脑图
IWorkbookBuilder提供了多种方式以方便做文件保存
```
String getFile();  // 返回当前文件的文件名 
void setFile(String file);  //设置当前文件的文件名

void save();    //保存工作簿到当前文件中
void save(String file);  //保存工作簿到指定文件中
void save(OutputStream output);  //保存工作簿到指定输出流中
void save(IOutputTarget target);  //保存工作簿到指定输出节点中
```