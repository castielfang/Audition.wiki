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

通过 IWorkbookBuilder 中的方法可以新建或者打开已有的脑图（workbooks），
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
 IWorkbookBuilder 提供了多种方式以方便做文件保存
```
String getFile();  // 返回当前文件的文件名 
void setFile(String file);  //设置当前文件的文件名

void save();    //保存工作簿到当前文件中
void save(String file);  //保存工作簿到指定文件中
void save(OutputStream output);  //保存工作簿到指定输出流中
void save(IOutputTarget target);  //保存工作簿到指定输出节点中
```
除工作簿之外，开发人员有时需要做临时存储(如果有附件时，临时存储是非常关键的，如果没有保存，这附件清单不可见)。在创建附件后，最好养成使用 saveTemp() 方法保存下临时文件
```
    void saveTemp();

    void setTempStorage(IStorage storage);
    IStorage getTempStorage();
    void setTempLocation(String tempLocation);
    String getTempLocation();
```

# 主题操作

## 创建和链接主题

当你打开 IWorkbook 后，就可以添加主题了。每个 IWorkbook 都有默认工作簿，每个工作簿都有根主题（Root Topic），从根主题开始添加新的主题。
```
ISheet defSheet = workbook.getPrimarySheet();
ITopic rootTopic = defSheet.getRootTopic();
rootTopic.setTitleText(“Root Topic”);
```
创建新的主题
```
ITopic topic1 = workbook.createTopic();
ITopic topic2 = workbook.createTopic();
ITopic topic3 = workbook.createTopic();
```
主题如果想要正常被使用，则需要通过成为另外一个主题的子主题方式加入到图中。子主题继承父主题的结构信息。另外，XMind会自动调整图的形状。删除一条支线时，并不会调整图形（除非这个被其它主题给重复使用）。删除子主题不会继承父主题的任何信息。在添加子主题时，可以通过标志位来控制是否链接：
```
rootTopic.add(topic1, ITopic.ATTACHED);
```
主题的子主题信息，通过顺序来添加（也通过顺序展示）。同时，你可以通过 add() 方法在指定位置（从0开始）插入一个子主题。下面一行代码展示插入topic2来作为图的第一个节点
```
rootTopic.add(topic2, 0, ITopic.ATTACHED);
```
当你需要插入一个独立的子主题时，需要注意设置主题的位置。任何未设置位置的独立主题都将被放在图的中心位置，因此会在展示时互相覆盖。如果你有好几个未设置位置的独立主题那么在根主题下面可以找到一个列表。独立主题是有序的，但是这个顺序没什么意义。设置独立主题时，需要创建一个 Point 对象来指定X/Y 轴值（以根主题为轴心）
```
Point detPoint = new Point(500, -400);
topic3.setPosition(detPoint);
rootTopic.add(topic3, ITopic.DETACHED);
```

## 主题设定
主题提供了一系列基本操作来获取指定信息，大部分操作都比较简洁

### 文本标题(Title Text)
文本标题是主题的一个关键属性，如果没有文本标题，则在图中显示为一个空框。设置文本标题的同时，你还可以设置主题的宽度。这种情况下，如果文本较短，XMind会将文本显示在下一行。同时可以使用样式来设置文本的对齐方式
```
topic1.setTitleText(“first subtopic”);
topic1.setTitleWidth(8);

topic2.setTitleText(“second subtopic”);
topic3.setTitleText(“third (detached) topic”);
```
### 折叠主题（Folding Topics）
当图过大时，经常需要将部分主题在不用时折叠起来。XMind提供了一种方式来折叠（或展开）一个主题的所有子主题。当主题被折叠时，所有子主题只会以 + 图标展示在主题后面。点击这个图标，会展开所有子主题。以下是设置折叠（展开）的API 
```
topic3.setFolded(true); // 折叠子主题

topic2.setFolded(false); // 按照默认方式展开子主题
```

### 超链接
添加超链会自动加入一个超链的图标，链接到超链地址。超链接支持三种类型：
1. URL地址：URL是最简单的超链
```
topic2.setHyperlink(“http://code.google.com/p/xmind3/w/list”);  // URL
```
2. 主题：只有当前所在图的主题能被超链链接到。超链格式为：xmind:#topicId - topicId指代主题的id信息（注意：id不是固定的，每次加载时会重新生成）
```
topic1.seHyperlink("xmind:#" + topic2.getId()); // topic
```
3. 附件：附件是最复杂的超链。附件必须存储在XMind的文档中，才能够有效，
```
topic3.setHyperlink("xap:attachments/filename"); // attachment
```

### 结构体（Structure）
XMind提供了多种结构体来画图。ITopic 上的 setStructureClass(String classname) 方法中，classname指代就是结构体的全名
```
topic2.setStructureClass("org.xmind.ui.fishbone.leftHeaded");
```
以下是几种结构体的介绍:

| 结构体类型  | 结构体名称 |
| --------- | ---- | 
| 思维导图(默认) | "" - 空字符串 | 
| 鱼骨图（向左） | org.xmind.ui.fishbone.leftHeaded | 
| 鱼骨图（向右） | org.xmind.ui.fishbone.rightHeaded | 
| 逻辑图（向左） | org.xmind.ui.logic.left | 
| 逻辑图（向右） | org.xmind.ui.logic.right | 
| 组织结构图（向下） | org.xmind.ui.org-chart.down | 
| 组织结构图（向上） | org.xmind.ui.org-chart.up | 
| 电子表格 | org.xmind.ui.spreadsheet | 
| 树状（左） | org.xmind.ui.tree.left | 
| 树状（右） | org.xmind.ui.tree.right | 
| 平衡图 | org.xmind.ui.map.floating |

### 标签（Labels）
标签会出现主题的下方，用于提供一些扩展信息。一个主题可以拥有多个标签，每个标签用分隔符隔离。可以在 setLabels() 方法中传入 Collection<String> 方式批量设置标签
```
Collection<String> labels = new ArrayList<String>();
labels.add("label1");
labels.add("label2");
topic2.setLabels(labels);
```

### 备注（Notes）
备注以图表的形式显示在主题文案的旁边，点击图表会弹出图层展示备注内容。因此设置一个备注比设置标签要困难些。

创建备注时，需要先创建一个 INotesContent （包含 IPlainNotesContent 和 IHtmlNotesContent 两种类型）对象。下面以如何设置一个简单文本的备注为例（设置Html会稍显复杂，但是类似）。内容对象一旦创建就已经设置完毕。

INotes 对象从主题中获取，如果主题上有备注则直接返回，没有时会自动创建一个备注并链接到主题。
```
IPlainNotesContent plainContent = (IPlainNotesContent) workbook.createNotesContent(INotes.PLAIN);
plainContent.setTextContent("This is the note");
INotes notes = topic1.getNotes();
notes.setContent(INotes.PLAIN, plainContent);
```

### 编号（Numbering）
编号使得XMind提供大纲或者自动对节点编号的功能。XMind提供了4个参数来设置编号
- format - 描述编号类型的字符串
- prefix - 编号前的文本
- suffix - 编号后的文本
- prepends - 是否添加父主题编号作为前置编号（INumbering 对象从主题中获取，如果没有则自动创建一个）
```
INumbering num = topic1.getNumbering();
num.setFormat("org.xmind.numbering.arabic");
num.setPrefix("Num: ");
num.setSuffix("x");
num.setPrependsParentNumbers(true);
```

| 编号格式 | 编号类型 |
| ------- | --------|
| 无 | org.xmind.numbering.none |
| 阿拉伯数字（1，2，3， ...） | org.xmind.numbering.arabic |
| 罗马数字（I, II, III, ...） | org.xmind.numbering.roman |
| 英文小写字母（a，b，c，...） | org.xmind.numbering.lowercase |
| 英文大写字母（A，B，C，...） | org.xmind.numbering.uppercase | 

## 样式设置(Setting the style)

## 附件（Attachments）
### 文件（Files）
### 图片（Images）


## 批注（Markers）

## 更改主题链接（Moving Topics）

## 边界（Boundaries）

## 概要（Summaries）

## 扩展主题（Extending Topics）

## 其它主题方法（Miscellaneous topic methods）

### 获取子主题（Getting children）
脑图是一个从根节点开始的树状图。我们经常需要获取遍历这棵树或者获取其中一个主题
```
boolean hasChildren = topic1.hasChildren(ITopic.ATTACHED); // 或者 ITopic.DETACHED、ITopic.SUMMARY

List<ITopic> allChildren = root.getAllChildren();//获取所有子节点信息
List<ITopic> attachedChildren = topic2.getChildren(ITopic.ATTACHED); //只能为 ITopic.ATTACHED、ITopic.DETACHED、ITopic.SUMMARY 三种中的一种
```
### 查找主题（searching for topics）

# 