### 12.1.1. ★☆☆: Start a New GRASS Session

要从QGIS启动GRASS，您需要像使用任何其他插件一样先进行激活：

1. 首先，打开一个新的QGIS工程。
2. In the Plugin Manager, enable GRASS 8 in the list: GRASS工具栏和GRASS面板将出现： 图 12.30 GRASS Toolbar and Panel

GRASS面板未激活，因为在使用GRASS之前，需要创建 `地图集` 。GRASS始终在数据库环境中工作，这意味着您需要将所有要使用的数据导入GRASS数据库。

GRASS数据库的结构非常简单，尽管第一次看到时感觉似乎非常复杂。您应该知道的最重要的一点是，数据库的上层是 `位置` 。每个 `位置` 可以包含不同的 `地图集` ：在 **每个** `地图集` 中，您都会找到 `永久` 地图集，因为它默认由GRASS创建。每个 `地图集` 都包含特定结构的数据 (栅格、矢量等)，但不用担心，GRASS会为您处理这些数据。

请记住: `位置` 包含 ``地图集` 包含的数据。有关更多信息，请访问 [GRASS网站](https://grass.osgeo.org/grass-stable/manuals/grass_database.html) 。

> 图 12.31 GRASS数据库结构 (来自GRASS文档)

### 12.1.2. ★☆☆: Start a New GRASS Project

1. 单击 插件 ► GRASS ► 新建地图集 菜单: 系统首先要求您选择GRASS数据库的位置 - 注意：文件夹及路径不能有中文等其他字符，否则创建失败。
2. 将所选文件夹设置为GRASS用于设置其数据库的目录：
3. 单击 下一步 。

GRASS需要创建一个 `位置` ，它描述了您将要使用的地理区域的最大范围，也称为 Grass `域` 。

> **备注**
>
> 域对GRASS极其重要，因为它描述了GRASS将解释所有被纳入图层的区域，而外面的一切都不会顾及。不用担心，在创建位置后，随时可以更改GRASS域的范围。

1. 新建位置并命名为 `SouthAfrica`:
2. 单击 下一步 。
3. 我们将使用 `WGS 84` ，因此搜索并选择此CRS：
4. 单击 下一步 。
5. 现在从下拉列表中选择域 South Africa ，然后单击 设置 :
6. 单击 下一步 。
7. 创建地图集，这将是您使用的地图文件。 完成后，您将看到一个对话框，其中包含所有输入信息的摘要。
8. 单击 完成 。
9. 在成功创建对话框中单击 确定 按钮。

您将看到GRASS面板变为激活状态，并可以使用所有GRASS工具。

### 12.1.3. ★☆☆: Loading Vector Data into GRASS

您现在有一个空白地图，在开始使用所有GRASS工具之前，必须将数据加载到GRASS数据库，特别是加载至 `地图集` 。不能对未加载到GRASS `地图集` 中的图层使用GRASS工具。

在GRASS数据库中加载数据有许多不同的方法，让我们从第一个开始。

#### ★☆☆: Load data using the QGIS Browser

在 ★☆☆ The Browser Panel 中我们发现，QGIS加载数据最简单快捷的方法是使用浏览器面板。

GRASS数据在QGIS浏览器中被识别为 *真正* 的GRASS数据，您可能会注意到它，因为您将在GRASS地图集旁边看到GRASS图标。此外，也可以在打开的地图集旁边看到 图标。

> **备注**
>
> 您将看到GRASS位置可以作为普通文件夹进行复制：GRASS `地图集` 数据是 文件夹中的数据。

可以轻松地将图层从文件夹 **拖放** 到GRASS地图集。

让我们尝试将 `roads` 图层导入到 `SouthAfrica` 位置的 `grass_mapset` 地图集。

转到浏览器，只需将 `roads` 图层从 `training_data.gpkg` GeoPackage 文件拖进 `grass_mapset` 地图集。

就这样！如果展开地图集，您将看到导入的 `roads` 图层。现在，您可以像其他所有图层一样，在QGIS中加载导入的图层。

> **小技巧**
>
> 也可以将图层从图层图例面板加载到浏览器面板中的地图集，这将大大加快您的工作流程！

#### ★☆☆: Load data using the GRASS Panel

我们现在使用 *long* 方法将 `rivers.shp` 图层加载到同一地图集中。

1. 像往常一样将数据加载到QGIS中。使用 `rivers.shp` 数据集 (在 `exercise_data/shapefile/` 文件夹中查找)
2. As soon as it is loaded, click on the Filter box of the `GRASS Panel` and find the vector import tool by entering the term `v.in.ogr.qgis` (available under File management ► Import into GRASS ► Import vector into GRASS): 警告 有两个类似的工具: `v.in.ogr.qgis` 和 `v.in.ogr.qgis.loc` ，我们正在寻找 **第一个** 。 `v` 代表 *矢量* ， `in` 意味着将数据导入GRASS数据库的函数， `ogr` 是用于读取矢量数据的程序库， `qgis` 表示工具将从已加载到QGIS中的矢量进行查找。
3. 找到此工具后，单击打开。在 Loaded Layer 框中选择 rivers 图层，然后键入并将其命名为 `g_rivers` ，以防混淆： 备注 ★★★ Note the extra import options provided under Advanced Options. These include the ability to add a WHERE clause for the SQL query used for importing the data.
4. 单击 运行 开始导入。
5. 完成后，单击 查看输出 按钮，在地图中查看新导入的GRASS图层。
6. 首先关闭导入工具 (单击 查看输出 右侧的 关闭 按钮)，然后关闭 GRASS工具 窗口。
7. 移除原 rivers 图层。

现在只剩下QGIS地图中仅显示导入的GRASS图层。

### 12.1.4. ★☆☆: Loading Raster Data into GRASS

可以使用与导入矢量图层相同的方法导入栅格图层。

我们将在GRASS地图集中导入图层 `srtm_41_19_4326.tif` 。

> **备注**
>
> 栅格图层已在恰当的 CRS `WGS 84` 中。如果您的图层处于不同的CRS，则必须在GRASS地图集的相同CRS中进行重投影。

1. 在QGIS中加载 `srtm_41_19_4326.tif` 图层。
2. 再次打开 GRASS工具 对话框。
3. Click on the Modules tab.
4. Search for `r.in.gdal.qgis` (available under File management ► Import into GRASS ► Import raster into GRASS ► Import raster into GRASS from QGIS view) and double click the tool to open the tool's dialog.
5. 将输入图层设置为 `srtm_41_19_4326.tif` ，输出为 `g_dem` 。
6. 单击 运行 。
7. 完成该处理后，单击 查看输出 。
8. 关闭 当前选项卡，然后 关闭 整个对话框。
9. 您现在可以移除原 `srtm_41_19_4326.tif` 图层。

### 12.1.5. ★☆☆ : Add Layers to Mapset

尝试从 `exercise_data/shapefile/` 文件夹在GRASS地图集中导入矢量图层 `water.shp` 和 `places.shp` 。正如我们对 `rivers` 所做的那样，将导入的图层重命名为 `g_water` 和 `g_places` ，避免混淆。

> **回答**
>
> 可以在浏览器中拖放图层 (矢量和栅格)，将其添加到GRASS地图集中 (请参阅 ★☆☆: Load data using the QGIS Browser) 或者使用 `v.in.gdal.qgis` (矢量图层) 和 `r.in.gdal.qgis` (栅格图层)。

### 12.1.6. ★☆☆ Open an existing GRASS Mapset

如果您已经有了GRASS地图集，可以在QGIS的另一个会话中轻松地重新打开。

有几种方法可以打开GRASS地图集，让我们来探索其中的一些方法。

单击 GRASS工具 窗口的 关闭地图集 按钮来关闭地图集。

#### ★☆☆: Using the GRASS plugin

1. Click on the Plugins ► GRASS ► Open Mapset menu.
2. 浏览到GRASS数据库文件夹：小心！您必须选择父文件夹，而不是GRASS地图集文件夹。实际上，GRASS将读取数据库的所有 `位置` 以及每个 `位置` 的所有 `地图集` ：
3. 选择我们之前创建的 `位置` SouthAfrica 和 `地图集` grass_mapset 。

就是这样！GRASS面板将变为激活状态，表示地图集已正确打开。

#### ★☆☆: Using the QGIS Browser

使用QGIS浏览器打开 `地图集` 更快捷、更简单：

1. 通过单击 GRASS工具 窗口的 关闭地图集 按钮来关闭地图集 (如果已打开)。
2. 在QGIS浏览器，浏览到GRASS数据库的文件夹。
3. 右键单击地图集 (请记住，地图集旁边有 GRASS 图标)，您会看到一些选项。
4. 单击 打开地图集:

地图集现已打开，并可以使用了！

> **小技巧**
>
> 右键单击GRASS地图集可为您提供许多不同的设置。尝试探索，并查看所有有用的选项。

### 12.2.1. ★☆☆: Create an aspect map

1. 打开 GRASS工具 选项卡
2. 从 grass_mapset 地图集加载 `g_dem` 栅格图层
3. 在 模块列表 选项卡的 过滤器 字段中搜索 r.aspect 模块
4. 打开工具并按如下进行设置，然后单击 运行 按钮：
5. 完成该过程后，单击 查看输出 将生成的图层加载到画布中：

该 `g_aspect` 图层存储在 grass_mapset 地图集，因此您可以从画布中移除图层，并随时重新加载。

### 12.2.2. ★☆☆: Get basic statistic of raster layer

我们想知道 `g_dem` 栅格图层的一些基本统计数据。

1. 打开 GRASS工具 选项卡
2. 从 grass_mapset 地图集加载 `g_dem` 栅格图层
3. 在 模块列表 选项卡的 过滤器 字段中搜索 r.info 模块
4. 如下设置工具，然后单击 运行:
5. 在输出选项卡，您将看到输出的一些栅格信息，如文件路径、行数和列数以及其他有用信息：

### 12.2.3. ★★☆GRASS: The Reclass Tool

重分类栅格图层是一项非常有用的工作。我们刚刚从 `g_dem` 图层创建了 `g_aspect` 图层。数值范围从0 (北) 经过 90 (东)、180 (南)、270 (西)，最后到360 (北)。可以根据指定 *规则* (北 = 1, 东 = 2, 南 = 3 和西 = 4) 将 `g_aspect` 图层重分类为4个 **类别** 。

Grass重分类工具接受具有定义规则的 `txt` 文件。编写规则非常简单，GRASS手册有详细的描述。

> **小技巧**
>
> 每个GRASS工具都有自己的帮助选项卡。花点时间阅读您正在使用工具的描述，不要错过一些有用的参数

1. 加载 `g_aspect` 图层，如果您没有创建，请返回 ★☆☆: Create an aspect map 章节。
2. 在 模块列表 选项卡的 过滤器 字段中搜索 r.reclass 模块
3. 打开工具，如下图所示进行设置。包含规则的文件位于 `exercise_data/grass/` 文件夹，命名为 `reclass_aspect.txt` 。
4. 单击 运行 并等待处理完成：
5. 单击 查看输出 ，将重分类的栅格加载到画布中 新图层仅由4个值 (1、2、3和4) 组成，更易于管理和处理。

> **小技巧**
>
> 使用文本编辑器打开 `reclass_aspect.txt` 查看规则并开始熟悉它们。此外，请深入阅读GRASS手册：其中指出了许多不同的示例。

### 12.2.4. ★★☆ : Reclassify with your GRASS rules

尝试将 `g_dem` 图层重分类为3个新类别：

- 从 0 到 1000，新值 = 1
- 从 1000 到 1400，新值 = 2
- 从 1400 到最大栅格值，新值 = 3

> **回答**
>
> 要找到栅格的最大值，请运行 `r.info` 工具：在控制台，将看到最大值是1699。您现在可以写规则了。
>
> 1. 打开文本编辑器并添加以下规则: 0 thru 1000 = 1 1000 thru 1400 = 2 1400 thru 1699 = 3
> 2. 保存为 `my_rules.txt` 文件并关闭文本编辑器。
> 3. 运行 `r.reclass` 工具：选择 `g_dem` 图层并加载刚刚保存的包含规则的文件。
> 4. 单击 运行 ，然后单击 查看输出 。您可以更改颜色，最终结果应如下图所示：

### 12.2.5. ★★☆: The Mapcalc Tool

Mapcalc工具类似于QGIS的栅格计算器。可以对一个或多个栅格图层执行数学运算，最终结果将是一个具有计算值的新图层。

下一个练习的目的是从 `g_dem` 栅格图层提取大于 1000 的值。

1. 在 模块列表 选项卡的 过滤器 字段中查找 r.mapcalc 模块。
2. 启动工具。 Mapcalc 对话框允许构建在栅格或栅格集合上执行分析序列。您将使用以下工具来执行此操作： 依次为：
  - 添加地图: 从当前GRASS地图集添加栅格文件。
  - 添加常量值: 添加要在函数中使用的常量值，本例中为1000
  - 添加运算符或函数: 添加要连接到输入和输出的运算符或函数，我们将使用运算符 `大于等于`
  - 添加连接: 连接元素。使用此工具，从一项的红点单击并拖动到另一项上的红点。正确连接到连接线的点将变为灰色。如果线或点为红色，表示连接不正确！
  - 选择项: 选择一项并移动所选项。
  - 删除所选项: 从当前Mapcalc工作表中移除选中项，但不是从地图集中删除 (如果它是现有栅格)
  - 打开: 打开已定义运算的现有文件
  - 保存: 将所有运算保存在一个文件中
  - 另存为: 将所有运算另存为磁盘上的新文件。
3. 使用这些工具，构建以下算法：
4. 单击 运行 ，然后单击 查看输出 ，查看地图中显示的输出内容：

这显示了地形高于1000米的所有区域。

> **小技巧**
>
> 通过单击 GRASS Mapcalc 工具栏上的最后一个按钮，还可以保存已创建的公式，并将其加载到另一个QGIS工程中。
