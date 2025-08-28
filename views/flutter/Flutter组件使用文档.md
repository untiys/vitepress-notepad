

# Flutter组件使用文档

本文档详细介绍Flutter中常用组件的属性和使用方法，参考UniApp的设计理念，帮助开发者快速上手Flutter开发。



[toc]

---

## 下载三方插件

~~~dart
pub.dev 网站 ，要下载支持最近版本的适配插件

比如： 下载fluttertoast  消息弹窗组件 ，可以改变消息提示的位置，上中下    
~~~



## 布局组件

### Container (容器)

类似于UniApp的`view`组件，是最基础的布局容器。

**属性：**


| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| child | Widget | null | 子组件 |
| alignment | AlignmentGeometry | null | 子组件对齐方式 |
| padding | EdgeInsetsGeometry | null | 内边距 |
| margin | EdgeInsetsGeometry | null | 外边距 |
| width | double | null | 宽度 |
| height | double | null | 高度 |
| decoration | BoxDecoration | null | 装饰（背景、边框等） |
| color | Color | null | 背景颜色 |
| transform | Matrix4 | null | 变换矩阵 |
| constraints | BoxConstraints | null | 约束条件 |
| clipBehavior | Clip | none | 裁剪行为 |

**示例：**
```dart
// 基础文本
Text(
  '这是一段普通文本',
  style: TextStyle(
    fontSize: 16,
    color: Colors.black,
  ),
)

// 样式丰富的文本
Text(
  '这是样式丰富的文本',
  style: TextStyle(
    fontSize: 20,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
    decoration: TextDecoration.underline,
    decorationColor: Colors.red,
    letterSpacing: 2.0,
    wordSpacing: 4.0,
    height: 1.5,
    shadows: [
      Shadow(
        offset: Offset(2.0, 2.0),
        blurRadius: 3.0,
        color: Colors.grey,
      ),
    ],
  ),
  textAlign: TextAlign.center,
  maxLines: 2,
  overflow: TextOverflow.ellipsis,
)

// 不同字体粗细
Column(
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text('FontWeight.w100', style: TextStyle(fontWeight: FontWeight.w100)),
    Text('FontWeight.w300', style: TextStyle(fontWeight: FontWeight.w300)),
    Text('FontWeight.normal', style: TextStyle(fontWeight: FontWeight.normal)),
    Text('FontWeight.w500', style: TextStyle(fontWeight: FontWeight.w500)),
    Text('FontWeight.w600', style: TextStyle(fontWeight: FontWeight.w600)),
    Text('FontWeight.bold', style: TextStyle(fontWeight: FontWeight.bold)),
    Text('FontWeight.w800', style: TextStyle(fontWeight: FontWeight.w800)),
    Text('FontWeight.w900', style: TextStyle(fontWeight: FontWeight.w900)),
  ],
)
```

### RichText (富文本)

支持多种样式的富文本组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| text | InlineSpan | null | 文本内容 |
| textAlign | TextAlign | start | 文本对齐 |
| textDirection | TextDirection | null | 文本方向 |
| softWrap | bool | true | 是否软换行 |
| overflow | TextOverflow | clip | 溢出处理 |
| textScaleFactor | double | null | 文本缩放因子 |
| maxLines | int | null | 最大行数 |
| locale | Locale | null | 本地化 |
| strutStyle | StrutStyle | null | 支柱样式 |
| textWidthBasis | TextWidthBasis | parent | 文本宽度基准 |
| textHeightBehavior | TextHeightBehavior | null | 文本高度行为 |

**示例：**
```dart
RichText(
  text: TextSpan(
    text: '这是一个',
    style: TextStyle(color: Colors.black, fontSize: 16),
    children: [
      TextSpan(
        text: '富文本',
        style: TextStyle(
          color: Colors.blue,
          fontWeight: FontWeight.bold,
          fontSize: 18,
        ),
      ),
      TextSpan(
        text: '示例，可以包含',
        style: TextStyle(color: Colors.black),
      ),
      TextSpan(
        text: '不同样式',
        style: TextStyle(
          color: Colors.red,
          fontStyle: FontStyle.italic,
          decoration: TextDecoration.underline,
        ),
      ),
      TextSpan(
        text: '的文本片段。',
        style: TextStyle(color: Colors.black),
      ),
    ],
  ),
  textAlign: TextAlign.center,
)

// 带点击事件的富文本
RichText(
  text: TextSpan(
    text: '阅读并同意',
    style: TextStyle(color: Colors.black),
    children: [
      TextSpan(
        text: '《用户协议》',
        style: TextStyle(
          color: Colors.blue,
          decoration: TextDecoration.underline,
        ),
        recognizer: TapGestureRecognizer()
          ..onTap = () {
            print('点击了用户协议');
          },
      ),
      TextSpan(
        text: '和',
        style: TextStyle(color: Colors.black),
      ),
      TextSpan(
        text: '《隐私政策》',
        style: TextStyle(
          color: Colors.blue,
          decoration: TextDecoration.underline,
        ),
        recognizer: TapGestureRecognizer()
          ..onTap = () {
            print('点击了隐私政策');
          },
      ),
    ],
  ),
)
```

### SelectableText (可选择文本)

可以选择和复制的文本组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| data | String | null | 文本内容 |
| style | TextStyle | null | 文本样式 |
| strutStyle | StrutStyle | null | 支柱样式 |
| textAlign | TextAlign | null | 文本对齐 |
| textDirection | TextDirection | null | 文本方向 |
| showCursor | bool | false | 是否显示光标 |
| autofocus | bool | false | 是否自动聚焦 |
| minLines | int | null | 最小行数 |
| maxLines | int | null | 最大行数 |
| cursorWidth | double | 2.0 | 光标宽度 |
| cursorHeight | double | null | 光标高度 |
| cursorRadius | Radius | null | 光标圆角 |
| cursorColor | Color | null | 光标颜色 |
| selectionHeightStyle | BoxHeightStyle | tight | 选择高度样式 |
| selectionWidthStyle | BoxWidthStyle | tight | 选择宽度样式 |
| dragStartBehavior | DragStartBehavior | start | 拖拽开始行为 |
| enableInteractiveSelection | bool | true | 是否启用交互选择 |
| selectionControls | TextSelectionControls | null | 选择控件 |
| onTap | GestureTapCallback | null | 点击回调 |
| scrollPhysics | ScrollPhysics | null | 滚动物理效果 |
| semanticsLabel | String | null | 语义标签 |
| textHeightBehavior | TextHeightBehavior | null | 文本高度行为 |
| textWidthBasis | TextWidthBasis | parent | 文本宽度基准 |
| onSelectionChanged | SelectionChangedCallback | null | 选择改变回调 |

**示例：**
```dart
SelectableText(
  '这是可以选择和复制的文本内容。长按可以选择文本，支持复制操作。',
  style: TextStyle(
    fontSize: 16,
    color: Colors.black87,
  ),
  textAlign: TextAlign.justify,
  showCursor: true,
  cursorColor: Colors.blue,
  onSelectionChanged: (selection, cause) {
    print('选择改变：${selection.toString()}');
  },
)

// 富文本可选择文本
SelectableText.rich(
  TextSpan(
    text: '这是',
    style: TextStyle(color: Colors.black),
    children: [
      TextSpan(
        text: '可选择的富文本',
        style: TextStyle(
          color: Colors.blue,
          fontWeight: FontWeight.bold,
        ),
      ),
      TextSpan(
        text: '，支持不同样式。',
        style: TextStyle(color: Colors.black),
      ),
    ],
  ),
)
```

---

## 导航组件

### Drawer (抽屉)

侧边抽屉导航组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| child | Widget | null | 抽屉内容 |
| elevation | double | 16.0 | 阴影高度 |
| backgroundColor | Color | null | 背景颜色 |
| width | double | null | 宽度 |
| semanticLabel | String | null | 语义标签 |
| shape | ShapeBorder | null | 形状 |

**示例：**
```dart
class DrawerExample extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('抽屉示例'),
        backgroundColor: Colors.blue,
      ),
      drawer: Drawer(
        child: ListView(
          padding: EdgeInsets.zero,
          children: [
            UserAccountsDrawerHeader(
              accountName: Text('用户名'),
              accountEmail: Text('user@example.com'),
              currentAccountPicture: CircleAvatar(
                backgroundImage: NetworkImage('https://example.com/avatar.jpg'),
              ),
              decoration: BoxDecoration(
                gradient: LinearGradient(
                  colors: [Colors.blue, Colors.purple],
                  begin: Alignment.topLeft,
                  end: Alignment.bottomRight,
                ),
              ),
            ),
            ListTile(
              leading: Icon(Icons.home),
              title: Text('首页'),
              onTap: () {
                Navigator.pop(context);
                // 导航到首页
              },
            ),
            ListTile(
              leading: Icon(Icons.person),
              title: Text('个人中心'),
              onTap: () {
                Navigator.pop(context);
                // 导航到个人中心
              },
            ),
            ListTile(
              leading: Icon(Icons.settings),
              title: Text('设置'),
              onTap: () {
                Navigator.pop(context);
                // 导航到设置页面
              },
            ),
            Divider(),
            ListTile(
              leading: Icon(Icons.help),
              title: Text('帮助'),
              onTap: () {
                Navigator.pop(context);
              },
            ),
            ListTile(
              leading: Icon(Icons.logout),
              title: Text('退出登录'),
              onTap: () {
                Navigator.pop(context);
                // 执行退出登录
              },
            ),
          ],
        ),
      ),
      body: Center(
        child: Text('主要内容区域'),
      ),
    );
  }
}
```

### BottomNavigationBar (底部导航栏)

底部导航栏组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| items | List<BottomNavigationBarItem> | null | 导航项列表 |
| currentIndex | int | 0 | 当前选中索引 |
| onTap | ValueChanged<int> | null | 点击回调 |
| type | BottomNavigationBarType | null | 导航栏类型 |
| fixedColor | Color | null | 固定颜色 |
| backgroundColor | Color | null | 背景颜色 |
| iconSize | double | 24.0 | 图标大小 |
| selectedItemColor | Color | null | 选中项颜色 |
| unselectedItemColor | Color | null | 未选中项颜色 |
| selectedIconTheme | IconThemeData | null | 选中图标主题 |
| unselectedIconTheme | IconThemeData | null | 未选中图标主题 |
| selectedFontSize | double | 14.0 | 选中字体大小 |
| unselectedFontSize | double | 12.0 | 未选中字体大小 |
| selectedLabelStyle | TextStyle | null | 选中标签样式 |
| unselectedLabelStyle | TextStyle | null | 未选中标签样式 |
| showSelectedLabels | bool | true | 是否显示选中标签 |
| showUnselectedLabels | bool | true | 是否显示未选中标签 |
| mouseCursor | MouseCursor | null | 鼠标光标 |
| enableFeedback | bool | true | 是否启用反馈 |
| landscapeLayout | BottomNavigationBarLandscapeLayout | null | 横屏布局 |

**示例：**
```dart
class BottomNavigationExample extends StatefulWidget {
  @override
  _BottomNavigationExampleState createState() => _BottomNavigationExampleState();
}

class _BottomNavigationExampleState extends State<BottomNavigationExample> {
  int _currentIndex = 0;
  
  final List<Widget> _pages = [
    Center(child: Text('首页', style: TextStyle(fontSize: 24))),
    Center(child: Text('搜索', style: TextStyle(fontSize: 24))),
    Center(child: Text('收藏', style: TextStyle(fontSize: 24))),
    Center(child: Text('我的', style: TextStyle(fontSize: 24))),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_currentIndex],
      bottomNavigationBar: BottomNavigationBar(
        type: BottomNavigationBarType.fixed,
        currentIndex: _currentIndex,
        onTap: (int index) {
          setState(() {
            _currentIndex = index;
          });
        },
        selectedItemColor: Colors.blue,
        unselectedItemColor: Colors.grey,
        backgroundColor: Colors.white,
        elevation: 8,
        items: [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            activeIcon: Icon(Icons.home, size: 28),
            label: '首页',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.search),
            activeIcon: Icon(Icons.search, size: 28),
            label: '搜索',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.favorite),
            activeIcon: Icon(Icons.favorite, size: 28),
            label: '收藏',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person),
            activeIcon: Icon(Icons.person, size: 28),
            label: '我的',
          ),
        ],
      ),
    );
  }
}
```

---

## 日期时间组件

### DatePicker (日期选择器)

日期选择组件。

**showDatePicker 参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| context | BuildContext | 上下文 |
| initialDate | DateTime | 初始日期 |
| firstDate | DateTime | 最早日期 |
| lastDate | DateTime | 最晚日期 |
| currentDate | DateTime | 当前日期 |
| initialEntryMode | DatePickerEntryMode | 初始输入模式 |
| selectableDayPredicate | SelectableDayPredicate | 可选日期判断 |
| helpText | String | 帮助文本 |
| cancelText | String | 取消文本 |
| confirmText | String | 确认文本 |
| locale | Locale | 本地化 |
| useRootNavigator | bool | 是否使用根导航 |
| routeSettings | RouteSettings | 路由设置 |
| textDirection | TextDirection | 文本方向 |
| builder | TransitionBuilder | 构建器 |
| initialDatePickerMode | DatePickerMode | 初始日期选择模式 |
| errorFormatText | String | 格式错误文本 |
| errorInvalidText | String | 无效错误文本 |
| fieldHintText | String | 字段提示文本 |
| fieldLabelText | String | 字段标签文本 |

**示例：**

```dart
class DatePickerExample extends StatefulWidget {
  @override
  _DatePickerExampleState createState() => _DatePickerExampleState();
}

class _DatePickerExampleState extends State<DatePickerExample> {
  DateTime? _selectedDate;
  DateTimeRange? _selectedDateRange;

  Future<void> _selectDate(BuildContext context) async {
    final DateTime? picked = await showDatePicker(
      context: context,
      initialDate: _selectedDate ?? DateTime.now(),
      firstDate: DateTime(2000),
      lastDate: DateTime(2030),
      locale: Locale('zh', 'CN'),
      helpText: '选择日期',
      cancelText: '取消',
      confirmText: '确定',
      selectableDayPredicate: (DateTime day) {
        // 只允许选择工作日
        return day.weekday < 6;
      },
    );
    if (picked != null && picked != _selectedDate) {
      setState(() {
        _selectedDate = picked;
      });
    }
  }

  Future<void> _selectDateRange(BuildContext context) async {
    final DateTimeRange? picked = await showDateRangePicker(
      context: context,
      firstDate: DateTime(2000),
      lastDate: DateTime(2030),
      initialDateRange: _selectedDateRange,
      helpText: '选择日期范围',
      cancelText: '取消',
      confirmText: '确定',
      saveText: '保存',
    );
    if (picked != null && picked != _selectedDateRange) {
      setState(() {
        _selectedDateRange = picked;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ElevatedButton(
          onPressed: () => _selectDate(context),
          child: Text(
            _selectedDate == null
                ? '选择日期'
                : '${_selectedDate!.year}-${_selectedDate!.month.toString().padLeft(2, '0')}-${_selectedDate!.day.toString().padLeft(2, '0')}',
          ),
        ),
        SizedBox(height: 16),
        ElevatedButton(
          onPressed: () => _selectDateRange(context),
          child: Text(
            _selectedDateRange == null
                ? '选择日期范围'
                : '${_selectedDateRange!.start.month}/${_selectedDateRange!.start.day} - ${_selectedDateRange!.end.month}/${_selectedDateRange!.end.day}',
          ),
        ),
      ],
    );
  }
}
### TimePicker (时间选择器)

时间选择组件。

**showTimePicker 参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| context | BuildContext | 上下文 |
| initialTime | TimeOfDay | 初始时间 |
| builder | TransitionBuilder | 构建器 |
| useRootNavigator | bool | 是否使用根导航 |
| initialEntryMode | TimePickerEntryMode | 初始输入模式 |
| helpText | String | 帮助文本 |
| cancelText | String | 取消文本 |
| confirmText | String | 确认文本 |
| hourLabelText | String | 小时标签文本 |
| minuteLabelText | String | 分钟标签文本 |
| errorInvalidText | String | 无效错误文本 |
| routeSettings | RouteSettings | 路由设置 |

**示例：**
```dart
class TimePickerExample extends StatefulWidget {
  @override
  _TimePickerExampleState createState() => _TimePickerExampleState();
}

class _TimePickerExampleState extends State<TimePickerExample> {
  TimeOfDay? _selectedTime;

  Future<void> _selectTime(BuildContext context) async {
    final TimeOfDay? picked = await showTimePicker(
      context: context,
      initialTime: _selectedTime ?? TimeOfDay.now(),
      helpText: '选择时间',
      cancelText: '取消',
      confirmText: '确定',
      hourLabelText: '小时',
      minuteLabelText: '分钟',
      initialEntryMode: TimePickerEntryMode.dial,
    );
    if (picked != null && picked != _selectedTime) {
      setState(() {
        _selectedTime = picked;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => _selectTime(context),
      child: Text(
        _selectedTime == null
            ? '选择时间'
            : '${_selectedTime!.hour.toString().padLeft(2, '0')}:${_selectedTime!.minute.toString().padLeft(2, '0')}',
      ),
    );
  }
}
```

---

## Tab组件

### TabBar (标签栏)

标签栏组件，通常与TabBarView配合使用。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| tabs | `List<Widget>` | null | 标签列表 |
| controller | TabController | null | 控制器 |
| isScrollable | bool | false | 是否可滚动 |
| padding | EdgeInsetsGeometry | null | 内边距 |
| indicatorColor | Color | null | 指示器颜色 |
| automaticIndicatorColorAdjustment | bool | true | 自动调整指示器颜色 |
| indicatorWeight | double | 2.0 | 指示器粗细 |
| indicatorPadding | EdgeInsetsGeometry | zero | 指示器内边距 |
| indicator | Decoration | null | 指示器装饰 |
| indicatorSize | TabBarIndicatorSize | null | 指示器大小 |
| labelColor | Color | null | 标签颜色 |
| labelStyle | TextStyle | null | 标签样式 |
| labelPadding | EdgeInsetsGeometry | null | 标签内边距 |
| unselectedLabelColor | Color | null | 未选中标签颜色 |
| unselectedLabelStyle | TextStyle | null | 未选中标签样式 |
| dragStartBehavior | DragStartBehavior | start | 拖拽开始行为 |
| overlayColor | MaterialStateProperty<Color> | null | 覆盖颜色 |
| mouseCursor | MouseCursor | null | 鼠标光标 |
| enableFeedback | bool | true | 是否启用反馈 |
| onTap | ValueChanged<int> | null | 点击回调 |
| physics | ScrollPhysics | null | 滚动物理效果 |

**示例：**
```dart
class TabExample extends StatefulWidget {
  @override
  _TabExampleState createState() => _TabExampleState();
}

class _TabExampleState extends State<TabExample> with TickerProviderStateMixin {
  late TabController _tabController;

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 4, vsync: this);
  }

  @override
  void dispose() {
    _tabController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Tab示例'),
        backgroundColor: Colors.blue,
        bottom: TabBar(
          controller: _tabController,
          isScrollable: false,
          indicatorColor: Colors.white,
          indicatorWeight: 3.0,
          labelColor: Colors.white,
          unselectedLabelColor: Colors.white70,
          labelStyle: TextStyle(
            fontSize: 16,
            fontWeight: FontWeight.bold,
          ),
          unselectedLabelStyle: TextStyle(
            fontSize: 14,
            fontWeight: FontWeight.normal,
          ),
          tabs: [
            Tab(
              icon: Icon(Icons.home),
              text: '首页',
            ),
            Tab(
              icon: Icon(Icons.search),
              text: '搜索',
            ),
            Tab(
              icon: Icon(Icons.favorite),
              text: '收藏',
            ),
            Tab(
              icon: Icon(Icons.person),
              text: '我的',
            ),
          ],
        ),
      ),
      body: TabBarView(
        controller: _tabController,
        children: [
          Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Icon(Icons.home, size: 64, color: Colors.blue),
                SizedBox(height: 16),
                Text('首页内容', style: TextStyle(fontSize: 24)),
              ],
            ),
          ),
          Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Icon(Icons.search, size: 64, color: Colors.green),
                SizedBox(height: 16),
                Text('搜索内容', style: TextStyle(fontSize: 24)),
              ],
            ),
          ),
          Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Icon(Icons.favorite, size: 64, color: Colors.red),
                SizedBox(height: 16),
                Text('收藏内容', style: TextStyle(fontSize: 24)),
              ],
            ),
          ),
          Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Icon(Icons.person, size: 64, color: Colors.purple),
                SizedBox(height: 16),
                Text('个人中心', style: TextStyle(fontSize: 24)),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

// 可滚动的Tab示例
class ScrollableTabExample extends StatefulWidget {
  @override
  _ScrollableTabExampleState createState() => _ScrollableTabExampleState();
}

class _ScrollableTabExampleState extends State<ScrollableTabExample> with TickerProviderStateMixin {
  late TabController _tabController;
  
  final List<String> _categories = [
    '推荐', '热点', '科技', '体育', '娱乐', '财经', '军事', '国际', '时尚', '游戏', '旅游', '健康'
  ];

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: _categories.length, vsync: this);
  }

  @override
  void dispose() {
    _tabController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('可滚动Tab'),
        backgroundColor: Colors.blue,
        bottom: TabBar(
          controller: _tabController,
          isScrollable: true,
          indicatorColor: Colors.white,
          labelColor: Colors.white,
          unselectedLabelColor: Colors.white70,
          tabs: _categories.map((category) => Tab(text: category)).toList(),
        ),
      ),
      body: TabBarView(
        controller: _tabController,
        children: _categories.map((category) {
          return Center(
            child: Text(
              '$category 内容',
              style: TextStyle(fontSize: 24),
            ),
          );
        }).toList(),
      ),
    );
  }
}
```

---

## 级联选择组件

### 省市区级联选择器

自定义的省市区级联选择组件。

**示例：**

```dart
class CascadingPicker extends StatefulWidget {
  final Function(String province, String city, String district)? onChanged;
  
  const CascadingPicker({Key? key, this.onChanged}) : super(key: key);

  @override
  _CascadingPickerState createState() => _CascadingPickerState();
}

class _CascadingPickerState extends State<CascadingPicker> {
  String? _selectedProvince;
  String? _selectedCity;
  String? _selectedDistrict;
  
  // 模拟数据
  final Map<String, Map<String, List<String>>> _data = {
    '北京市': {
      '北京市': ['东城区', '西城区', '朝阳区', '丰台区', '石景山区', '海淀区', '门头沟区', '房山区']
    },
    '上海市': {
      '上海市': ['黄浦区', '徐汇区', '长宁区', '静安区', '普陀区', '虹口区', '杨浦区', '闵行区']
    },
    '广东省': {
      '广州市': ['荔湾区', '越秀区', '海珠区', '天河区', '白云区', '黄埔区', '番禺区', '花都区'],
      '深圳市': ['罗湖区', '福田区', '南山区', '宝安区', '龙岗区', '盐田区', '龙华区', '坪山区'],
      '珠海市': ['香洲区', '斗门区', '金湾区']
    },
    '江苏省': {
      '南京市': ['玄武区', '秦淮区', '建邺区', '鼓楼区', '浦口区', '栖霞区', '雨花台区', '江宁区'],
      '苏州市': ['虎丘区', '吴中区', '相城区', '姑苏区', '吴江区', '常熟市', '张家港市', '昆山市']
    }
  };

  List<String> get _provinces => _data.keys.toList();
  
  List<String> get _cities {
    if (_selectedProvince == null) return [];
    return _data[_selectedProvince]?.keys.toList() ?? [];
  }
  
  List<String> get _districts {
    if (_selectedProvince == null || _selectedCity == null) return [];
    return _data[_selectedProvince]?[_selectedCity] ?? [];
  }

  void _onProvinceChanged(String? value) {
    setState(() {
      _selectedProvince = value;
      _selectedCity = null;
      _selectedDistrict = null;
    });
    _notifyChange();
  }

  void _onCityChanged(String? value) {
    setState(() {
      _selectedCity = value;
      _selectedDistrict = null;
    });
    _notifyChange();
  }

  void _onDistrictChanged(String? value) {
    setState(() {
      _selectedDistrict = value;
    });
    _notifyChange();
  }

  void _notifyChange() {
    if (widget.onChanged != null && 
        _selectedProvince != null && 
        _selectedCity != null && 
        _selectedDistrict != null) {
      widget.onChanged!(_selectedProvince!, _selectedCity!, _selectedDistrict!);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 省份选择
        DropdownButtonFormField<String>(
          decoration: InputDecoration(
            labelText: '省份',
            border: OutlineInputBorder(),
          ),
          value: _selectedProvince,
          items: _provinces.map((province) {
            return DropdownMenuItem<String>(
              value: province,
              child: Text(province),
            );
          }).toList(),
          onChanged: _onProvinceChanged,
        ),
        SizedBox(height: 16),
        
        // 城市选择
        DropdownButtonFormField<String>(
          decoration: InputDecoration(
            labelText: '城市',
            border: OutlineInputBorder(),
          ),
          value: _selectedCity,
          items: _cities.map((city) {
            return DropdownMenuItem<String>(
              value: city,
              child: Text(city),
            );
          }).toList(),
          onChanged: _selectedProvince == null ? null : _onCityChanged,
        ),
        SizedBox(height: 16),
        
        // 区县选择
        DropdownButtonFormField<String>(
          decoration: InputDecoration(
            labelText: '区县',
            border: OutlineInputBorder(),
          ),
          value: _selectedDistrict,
          items: _districts.map((district) {
            return DropdownMenuItem<String>(
              value: district,
              child: Text(district),
            );
          }).toList(),
          onChanged: _selectedCity == null ? null : _onDistrictChanged,
        ),
      ],
    );
  }
}

// 使用示例
class CascadingPickerExample extends StatefulWidget {
  @override
  _CascadingPickerExampleState createState() => _CascadingPickerExampleState();
}

class _CascadingPickerExampleState extends State<CascadingPickerExample> {
  String _selectedAddress = '请选择地址';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('省市区级联选择'),
        backgroundColor: Colors.blue,
      ),
      body: Padding(
        padding: EdgeInsets.all(16),
        children: [
          Text(
            '选择的地址：$_selectedAddress',
            style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
          ),
          SizedBox(height: 24),
          CascadingPicker(
            onChanged: (province, city, district) {
              setState(() {
                _selectedAddress = '$province $city $district';
              });
            },
          ),
        ],
      ),
    );
  }
}
```

---

## 图片组件

### Image (图片)

图片显示组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| image | ImageProvider | null | 图片提供者 |
| frameBuilder | ImageFrameBuilder | null | 帧构建器 |
| loadingBuilder | ImageLoadingBuilder | null | 加载构建器 |
| errorBuilder | ImageErrorWidgetBuilder | null | 错误构建器 |
| semanticLabel | String | null | 语义标签 |
| excludeFromSemantics | bool | false | 是否排除语义 |
| width | double | null | 宽度 |
| height | double | null | 高度 |
| color | Color | null | 颜色 |
| opacity | Animation<double> | null | 透明度动画 |
| colorBlendMode | BlendMode | null | 颜色混合模式 |
| fit | BoxFit | null | 适应方式 |
| alignment | AlignmentGeometry | center | 对齐方式 |
| repeat | ImageRepeat | noRepeat | 重复方式 |
| centerSlice | Rect | null | 中心切片 |
| matchTextDirection | bool | false | 是否匹配文本方向 |
| gaplessPlayback | bool | false | 是否无缝播放 |
| isAntiAlias | bool | false | 是否抗锯齿 |
| filterQuality | FilterQuality | low | 过滤质量 |

**示例：**
```dart
class ImageExample extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 网络图片
        Image.network(
          'https://picsum.photos/300/200',
          width: 300,
          height: 200,
          fit: BoxFit.cover,
          loadingBuilder: (context, child, loadingProgress) {
            if (loadingProgress == null) return child;
            return Container(
              width: 300,
              height: 200,
              child: Center(
                child: CircularProgressIndicator(
                  value: loadingProgress.expectedTotalBytes != null
                      ? loadingProgress.cumulativeBytesLoaded / loadingProgress.expectedTotalBytes!
                      : null,
                ),
              ),
            );
          },
          errorBuilder: (context, error, stackTrace) {
            return Container(
              width: 300,
              height: 200,
              color: Colors.grey[300],
              child: Icon(
                Icons.error,
                color: Colors.red,
                size: 50,
              ),
            );
          },
        ),
        SizedBox(height: 16),
        
        // 本地资源图片
        Image.asset(
          'assets/images/logo.png',
          width: 100,
          height: 100,
          fit: BoxFit.contain,
        ),
        SizedBox(height: 16),
        
        // 圆形头像
        CircleAvatar(
          radius: 50,
          backgroundImage: NetworkImage('https://picsum.photos/100/100'),
          backgroundColor: Colors.grey[300],
          child: Icon(
            Icons.person,
            size: 50,
            color: Colors.white,
          ),
        ),
        SizedBox(height: 16),
        
        // 带边框的圆形图片
        Container(
          width: 120,
          height: 120,
          decoration: BoxDecoration(
            shape: BoxShape.circle,
            border: Border.all(
              color: Colors.blue,
              width: 3,
            ),
          ),
          child: ClipOval(
            child: Image.network(
              'https://picsum.photos/120/120',
              fit: BoxFit.cover,
            ),
          ),
        ),
        SizedBox(height: 16),
        
        // 圆角矩形图片
        ClipRRect(
          borderRadius: BorderRadius.circular(12),
          child: Image.network(
            'https://picsum.photos/250/150',
            width: 250,
            height: 150,
            fit: BoxFit.cover,
          ),
        ),
      ],
    );
  }
}
---

## 列表组件

### ListView (列表视图)

可滚动的列表组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| children | List<Widget> | null | 子组件列表 |
| scrollDirection | Axis | vertical | 滚动方向 |
| reverse | bool | false | 是否反向 |
| controller | ScrollController | null | 滚动控制器 |
| primary | bool | null | 是否主滚动视图 |
| physics | ScrollPhysics | null | 滚动物理效果 |
| shrinkWrap | bool | false | 是否收缩包装 |
| padding | EdgeInsetsGeometry | null | 内边距 |
| itemExtent | double | null | 项目范围 |
| prototypeItem | Widget | null | 原型项目 |
| addAutomaticKeepAlives | bool | true | 是否自动保持活跃 |
| addRepaintBoundaries | bool | true | 是否添加重绘边界 |
| addSemanticIndexes | bool | true | 是否添加语义索引 |
| cacheExtent | double | null | 缓存范围 |
| semanticChildCount | int | null | 语义子项数量 |
| dragStartBehavior | DragStartBehavior | start | 拖拽开始行为 |
| keyboardDismissBehavior | ScrollViewKeyboardDismissBehavior | manual | 键盘消失行为 |
| restorationId | String | null | 恢复ID |
| clipBehavior | Clip | hardEdge | 裁剪行为 |

**示例：**
```dart
class ListViewExample extends StatelessWidget {
  final List<String> items = List.generate(50, (index) => '项目 ${index + 1}');

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 基础列表
        Container(
          height: 200,
          child: ListView(
            children: [
              ListTile(
                leading: Icon(Icons.map),
                title: Text('地图'),
                subtitle: Text('查看地图'),
                trailing: Icon(Icons.arrow_forward_ios),
                onTap: () {
                  print('点击了地图');
                },
              ),
              ListTile(
                leading: Icon(Icons.photo_album),
                title: Text('相册'),
                subtitle: Text('查看照片'),
                trailing: Icon(Icons.arrow_forward_ios),
                onTap: () {
                  print('点击了相册');
                },
              ),
              ListTile(
                leading: Icon(Icons.phone),
                title: Text('电话'),
                subtitle: Text('拨打电话'),
                trailing: Icon(Icons.arrow_forward_ios),
                onTap: () {
                  print('点击了电话');
                },
              ),
            ],
          ),
        ),
        
        SizedBox(height: 16),
        
        // 构建器列表
        Expanded(
          child: ListView.builder(
            itemCount: items.length,
            itemBuilder: (context, index) {
              return Card(
                margin: EdgeInsets.symmetric(horizontal: 16, vertical: 4),
                child: ListTile(
                  leading: CircleAvatar(
                    backgroundColor: Colors.blue,
                    child: Text('${index + 1}'),
                  ),
                  title: Text(items[index]),
                  subtitle: Text('这是第${index + 1}个项目的描述'),
                  trailing: PopupMenuButton(
                    itemBuilder: (context) => [
                      PopupMenuItem(
                        value: 'edit',
                        child: Text('编辑'),
                      ),
                      PopupMenuItem(
                        value: 'delete',
                        child: Text('删除'),
                      ),
                    ],
                    onSelected: (value) {
                      print('选择了：$value');
                    },
                  ),
                  onTap: () {
                    print('点击了：${items[index]}');
                  },
                ),
              );
            },
          ),
        ),
      ],
    );
  }
}

// 分隔符列表
class SeparatedListExample extends StatelessWidget {
  final List<String> items = List.generate(20, (index) => '联系人 ${index + 1}');

  @override
  Widget build(BuildContext context) {
    return ListView.separated(
      itemCount: items.length,
      separatorBuilder: (context, index) => Divider(
        height: 1,
        color: Colors.grey[300],
      ),
      itemBuilder: (context, index) {
        return ListTile(
          leading: CircleAvatar(
            backgroundImage: NetworkImage('https://picsum.photos/40/40?random=$index'),
          ),
          title: Text(items[index]),
          subtitle: Text('电话：138****${1000 + index}'),
          trailing: Icon(Icons.call),
          onTap: () {
            print('拨打电话给：${items[index]}');
          },
        );
      },
    );
  }
}
```

### GridView (网格视图)

网格布局组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| gridDelegate | SliverGridDelegate | null | 网格代理 |
| children | List<Widget> | null | 子组件列表 |
| scrollDirection | Axis | vertical | 滚动方向 |
| reverse | bool | false | 是否反向 |
| controller | ScrollController | null | 滚动控制器 |
| primary | bool | null | 是否主滚动视图 |
| physics | ScrollPhysics | null | 滚动物理效果 |
| shrinkWrap | bool | false | 是否收缩包装 |
| padding | EdgeInsetsGeometry | null | 内边距 |
| addAutomaticKeepAlives | bool | true | 是否自动保持活跃 |
| addRepaintBoundaries | bool | true | 是否添加重绘边界 |
| addSemanticIndexes | bool | true | 是否添加语义索引 |
| cacheExtent | double | null | 缓存范围 |
| semanticChildCount | int | null | 语义子项数量 |
| dragStartBehavior | DragStartBehavior | start | 拖拽开始行为 |
| keyboardDismissBehavior | ScrollViewKeyboardDismissBehavior | manual | 键盘消失行为 |
| restorationId | String | null | 恢复ID |
| clipBehavior | Clip | hardEdge | 裁剪行为 |

**示例：**
```dart
class GridViewExample extends StatelessWidget {
  final List<Color> colors = [
    Colors.red, Colors.green, Colors.blue, Colors.orange,
    Colors.purple, Colors.teal, Colors.pink, Colors.indigo,
    Colors.amber, Colors.cyan, Colors.lime, Colors.brown,
  ];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 固定列数网格
        Container(
          height: 200,
          child: GridView.count(
            crossAxisCount: 3,
            crossAxisSpacing: 8,
            mainAxisSpacing: 8,
            padding: EdgeInsets.all(16),
            children: List.generate(9, (index) {
              return Container(
                decoration: BoxDecoration(
                  color: colors[index % colors.length],
                  borderRadius: BorderRadius.circular(8),
                ),
                child: Center(
                  child: Text(
                    '${index + 1}',
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 24,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
              );
            }),
          ),
        ),
        
        SizedBox(height: 16),
        
        // 固定宽度网格
        Expanded(
          child: GridView.extent(
            maxCrossAxisExtent: 120,
            crossAxisSpacing: 8,
            mainAxisSpacing: 8,
            padding: EdgeInsets.all(16),
            children: List.generate(20, (index) {
              return Card(
                elevation: 4,
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Icon(
                      Icons.apps,
                      size: 40,
                      color: colors[index % colors.length],
                    ),
                    SizedBox(height: 8),
                    Text(
                      '应用${index + 1}',
                      style: TextStyle(fontSize: 12),
                    ),
                  ],
                ),
              );
            }),
          ),
        ),
      ],
    );
  }
}

// 构建器网格
class GridBuilderExample extends StatelessWidget {
  final List<String> items = List.generate(50, (index) => '图片 ${index + 1}');

  @override
  Widget build(BuildContext context) {
    return GridView.builder(
      gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        crossAxisSpacing: 8,
        mainAxisSpacing: 8,
        childAspectRatio: 1.0,
      ),
      padding: EdgeInsets.all(16),
      itemCount: items.length,
      itemBuilder: (context, index) {
        return Card(
          clipBehavior: Clip.antiAlias,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Expanded(
                child: Image.network(
                  'https://picsum.photos/200/200?random=$index',
                  fit: BoxFit.cover,
                ),
              ),
              Padding(
                padding: EdgeInsets.all(8),
                child: Text(
                  items[index],
                  style: TextStyle(fontWeight: FontWeight.bold),
                  textAlign: TextAlign.center,
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```

---

## 按钮组件

### ElevatedButton (凸起按钮)

 Material Design 凸起按钮。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| onPressed | VoidCallback | null | 点击回调 |
| onLongPress | VoidCallback | null | 长按回调 |
| onHover | ValueChanged<bool> | null | 悬停回调 |
| onFocusChange | ValueChanged<bool> | null | 焦点改变回调 |
| style | ButtonStyle | null | 按钮样式 |
| focusNode | FocusNode | null | 焦点节点 |
| autofocus | bool | false | 是否自动聚焦 |
| clipBehavior | Clip | none | 裁剪行为 |
| child | Widget | null | 子组件 |

**示例：**
```dart
class ButtonExample extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 基础凸起按钮
        ElevatedButton(
          onPressed: () {
            print('点击了凸起按钮');
          },
          child: Text('凸起按钮'),
        ),
        SizedBox(height: 16),
        
        // 自定义样式的凸起按钮
        ElevatedButton(
          onPressed: () {
            print('点击了自定义按钮');
          },
          style: ElevatedButton.styleFrom(
            backgroundColor: Colors.red,
            foregroundColor: Colors.white,
            elevation: 8,
            shadowColor: Colors.red.withOpacity(0.5),
            shape: RoundedRectangleBorder(
              borderRadius: BorderRadius.circular(20),
            ),
            padding: EdgeInsets.symmetric(horizontal: 32, vertical: 16),
            textStyle: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.bold,
            ),
          ),
          child: Text('自定义按钮'),
        ),
        SizedBox(height: 16),
        
        // 带图标的按钮
        ElevatedButton.icon(
          onPressed: () {
            print('点击了图标按钮');
          },
          icon: Icon(Icons.download),
          label: Text('下载'),
          style: ElevatedButton.styleFrom(
            backgroundColor: Colors.green,
          ),
        ),
        SizedBox(height: 16),
        
        // 禁用按钮
        ElevatedButton(
          onPressed: null,
          child: Text('禁用按钮'),
        ),
      ],
    );
  }
}
```

### TextButton (文本按钮)

文本按钮组件。

**示例：**
```dart
class TextButtonExample extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 基础文本按钮
        TextButton(
          onPressed: () {
            print('点击了文本按钮');
          },
          child: Text('文本按钮'),
        ),
        
        // 自定义样式文本按钮
        TextButton(
          onPressed: () {
            print('点击了自定义文本按钮');
          },
          style: TextButton.styleFrom(
            foregroundColor: Colors.red,
            textStyle: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.bold,
            ),
          ),
          child: Text('自定义文本按钮'),
        ),
        
        // 带图标的文本按钮
        TextButton.icon(
          onPressed: () {
            print('点击了图标文本按钮');
          },
          icon: Icon(Icons.share),
          label: Text('分享'),
        ),
      ],
    );
  }
}
```

### OutlinedButton (轮廓按钮)

轮廓按钮组件。

**示例：**
```dart
class OutlinedButtonExample extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 基础轮廓按钮
        OutlinedButton(
          onPressed: () {
            print('点击了轮廓按钮');
          },
          child: Text('轮廓按钮'),
        ),
        
        // 自定义样式轮廓按钮
        OutlinedButton(
          onPressed: () {
            print('点击了自定义轮廓按钮');
          },
          style: OutlinedButton.styleFrom(
            foregroundColor: Colors.blue,
            side: BorderSide(
              color: Colors.blue,
              width: 2,
            ),
            shape: RoundedRectangleBorder(
              borderRadius: BorderRadius.circular(20),
            ),
          ),
          child: Text('自定义轮廓按钮'),
        ),
        
        // 带图标的轮廓按钮
        OutlinedButton.icon(
          onPressed: () {
            print('点击了图标轮廓按钮');
          },
          icon: Icon(Icons.edit),
          label: Text('编辑'),
        ),
      ],
    );
  }
}
```

### IconButton (图标按钮)

图标按钮组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| onPressed | VoidCallback | null | 点击回调 |
| iconSize | double | 24.0 | 图标大小 |
| visualDensity | VisualDensity | null | 视觉密度 |
| padding | EdgeInsetsGeometry | 8.0 | 内边距 |
| alignment | AlignmentGeometry | center | 对齐方式 |
| splashRadius | double | null | 水波纹半径 |
| color | Color | null | 图标颜色 |
| focusColor | Color | null | 焦点颜色 |
| hoverColor | Color | null | 悬停颜色 |
| highlightColor | Color | null | 高亮颜色 |
| splashColor | Color | null | 水波纹颜色 |
| disabledColor | Color | null | 禁用颜色 |
| mouseCursor | MouseCursor | null | 鼠标光标 |
| focusNode | FocusNode | null | 焦点节点 |
| autofocus | bool | false | 是否自动聚焦 |
| tooltip | String | null | 工具提示 |
| enableFeedback | bool | true | 是否启用反馈 |
| constraints | BoxConstraints | null | 约束 |
| icon | Widget | null | 图标 |

**示例：**
```dart
class IconButtonExample extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.spaceEvenly,
      children: [
        // 基础图标按钮
        IconButton(
          onPressed: () {
            print('点击了收藏');
          },
          icon: Icon(Icons.favorite),
          color: Colors.red,
          iconSize: 32,
          tooltip: '收藏',
        ),
        
        // 分享按钮
        IconButton(
          onPressed: () {
            print('点击了分享');
          },
          icon: Icon(Icons.share),
          color: Colors.blue,
          iconSize: 32,
          tooltip: '分享',
        ),
        
        // 更多按钮
        IconButton(
          onPressed: () {
            print('点击了更多');
          },
          icon: Icon(Icons.more_vert),
          color: Colors.grey,
          iconSize: 32,
          tooltip: '更多',
        ),
      ],
    );
  }
}
```

---

## 进度指示器组件

### CircularProgressIndicator (圆形进度指示器)

圆形进度指示器组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| value | double | null | 进度值(0.0-1.0) |
| backgroundColor | Color | null | 背景颜色 |
| color | Color | null | 前景颜色 |
| valueColor | Animation<Color> | null | 值颜色动画 |
| strokeWidth | double | 4.0 | 线条宽度 |
| semanticsLabel | String | null | 语义标签 |
| semanticsValue | String | null | 语义值 |

**示例：**
```dart
class ProgressIndicatorExample extends StatefulWidget {
  @override
  _ProgressIndicatorExampleState createState() => _ProgressIndicatorExampleState();
}

class _ProgressIndicatorExampleState extends State<ProgressIndicatorExample> with TickerProviderStateMixin {
  late AnimationController _controller;
  double _progress = 0.0;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: Duration(seconds: 3),
      vsync: this,
    );
    
    _controller.addListener(() {
      setState(() {
        _progress = _controller.value;
      });
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 不确定进度的圆形指示器
        CircularProgressIndicator(),
        SizedBox(height: 24),
        
        // 确定进度的圆形指示器
        CircularProgressIndicator(
          value: _progress,
          backgroundColor: Colors.grey[300],
          valueColor: AlwaysStoppedAnimation<Color>(Colors.blue),
          strokeWidth: 8,
        ),
        SizedBox(height: 16),
        
        Text(
          '进度：${(_progress * 100).toInt()}%',
          style: TextStyle(fontSize: 16),
        ),
        SizedBox(height: 24),
        
        // 自定义颜色的圆形指示器
        CircularProgressIndicator(
          value: _progress,
          backgroundColor: Colors.red[100],
          valueColor: AlwaysStoppedAnimation<Color>(Colors.red),
          strokeWidth: 6,
        ),
        SizedBox(height: 24),
        
        // 控制按钮
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: [
            ElevatedButton(
              onPressed: () {
                _controller.forward();
              },
              child: Text('开始'),
            ),
            ElevatedButton(
              onPressed: () {
                _controller.reset();
              },
              child: Text('重置'),
            ),
          ],
        ),
      ],
    );
  }
}
```

### LinearProgressIndicator (线性进度指示器)

线性进度指示器组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| value | double | null | 进度值(0.0-1.0) |
| backgroundColor | Color | null | 背景颜色 |
| color | Color | null | 前景颜色 |
| valueColor | Animation<Color> | null | 值颜色动画 |
| minHeight | double | null | 最小高度 |
| semanticsLabel | String | null | 语义标签 |
| semanticsValue | String | null | 语义值 |

**示例：**
```dart
class LinearProgressExample extends StatefulWidget {
  @override
  _LinearProgressExampleState createState() => _LinearProgressExampleState();
}

class _LinearProgressExampleState extends State<LinearProgressExample> with TickerProviderStateMixin {
  late AnimationController _controller;
  double _downloadProgress = 0.0;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: Duration(seconds: 5),
      vsync: this,
    );
    
    _controller.addListener(() {
      setState(() {
        _downloadProgress = _controller.value;
      });
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 不确定进度的线性指示器
        LinearProgressIndicator(),
        SizedBox(height: 24),
        
        // 确定进度的线性指示器
        LinearProgressIndicator(
          value: _downloadProgress,
          backgroundColor: Colors.grey[300],
          valueColor: AlwaysStoppedAnimation<Color>(Colors.green),
          minHeight: 8,
        ),
        SizedBox(height: 16),
        
        Text(
          '下载进度：${(_downloadProgress * 100).toInt()}%',
          style: TextStyle(fontSize: 16),
        ),
        SizedBox(height: 24),
        
        // 自定义样式的线性指示器
        Container(
          height: 20,
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(10),
            color: Colors.grey[300],
          ),
          child: ClipRRect(
            borderRadius: BorderRadius.circular(10),
            child: LinearProgressIndicator(
              value: _downloadProgress,
              backgroundColor: Colors.transparent,
              valueColor: AlwaysStoppedAnimation<Color>(Colors.blue),
              minHeight: 20,
            ),
          ),
        ),
        SizedBox(height: 24),
        
        // 控制按钮
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: [
            ElevatedButton(
              onPressed: () {
                _controller.forward();
              },
              child: Text('开始下载'),
            ),
            ElevatedButton(
              onPressed: () {
                _controller.stop();
              },
              child: Text('暂停'),
            ),
            ElevatedButton(
              onPressed: () {
                _controller.reset();
              },
              child: Text('重置'),
            ),
          ],
        ),
      ],
    );
  }
}
```

---

## 总结

本文档详细介绍了Flutter中常用的组件及其属性和使用方法，包括：

1. **布局组件**：Container、Row、Column、Stack、Flex、Wrap等
2. **表单组件**：TextField、TextFormField、Form等
3. **选择组件**：Checkbox、Radio、Switch、DropdownButton等
4. **对话框组件**：AlertDialog、SimpleDialog、SnackBar、BottomSheet等
5. **容器组件**：Card、Expanded、Flexible、SizedBox、Padding、Center、Align等
6. **文本组件**：Text、RichText、SelectableText等
7. **导航组件**：Drawer、BottomNavigationBar等
8. **日期时间组件**：DatePicker、TimePicker等
9. **Tab组件**：TabBar、TabBarView等
10. **级联选择组件**：省市区级联选择器等
11. **图片组件**：Image、CircleAvatar等
12. **列表组件**：ListView、GridView等
13. **按钮组件**：ElevatedButton、TextButton、OutlinedButton、IconButton等
14. **进度指示器组件**：CircularProgressIndicator、LinearProgressIndicator等

每个组件都提供了详细的属性说明和实用的代码示例，帮助开发者快速掌握Flutter组件的使用方法。这些组件是构建Flutter应用的基础，熟练掌握它们对于Flutter开发非常重要。

建议在实际开发中：
1. 根据UI设计选择合适的组件
2. 合理使用布局组件进行页面布局
3. 注意组件的性能优化，如使用ListView.builder而不是ListView
4. 保持代码的可读性和可维护性
5. 遵循Material Design设计规范

希望这份文档能够帮助您更好地学习和使用Flutter！```Container(
  width: 200,
  height: 100,
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(8),
    boxShadow: [
      BoxShadow(
        color: Colors.grey.withOpacity(0.5),
        spreadRadius: 2,
        blurRadius: 5,
        offset: Offset(0, 3),
      ),
    ],
    border: Border.all(color: Colors.grey, width: 1),
  ),
  child: Text(
    'Hello Flutter',
    style: TextStyle(color: Colors.white),
  ),
)
```

### Row (水平布局)

水平排列子组件的布局组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| children | List<Widget> | [] | 子组件列表 |
| mainAxisAlignment | MainAxisAlignment | start | 主轴对齐方式 |
| crossAxisAlignment | CrossAxisAlignment | center | 交叉轴对齐方式 |
| mainAxisSize | MainAxisSize | max | 主轴尺寸 |
| textDirection | TextDirection | null | 文本方向 |
| verticalDirection | VerticalDirection | down | 垂直方向 |

**MainAxisAlignment 选项：**
- `start`: 起始位置对齐
- `end`: 结束位置对齐
- `center`: 居中对齐
- `spaceBetween`: 两端对齐，中间等间距
- `spaceAround`: 每个元素周围等间距
- `spaceEvenly`: 所有间距相等

**示例：**
```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: [
    Icon(Icons.home, size: 30),
    Text('首页', style: TextStyle(fontSize: 16)),
    Icon(Icons.settings, size: 30),
  ],
)
```

### Column (垂直布局)

垂直排列子组件的布局组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| children | List<Widget> | [] | 子组件列表 |
| mainAxisAlignment | MainAxisAlignment | start | 主轴对齐方式 |
| crossAxisAlignment | CrossAxisAlignment | center | 交叉轴对齐方式 |
| mainAxisSize | MainAxisSize | max | 主轴尺寸 |
| textDirection | TextDirection | null | 文本方向 |
| verticalDirection | VerticalDirection | down | 垂直方向 |

**示例：**
```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.stretch,
  children: [
    Text(
      '标题',
      style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
    ),
    SizedBox(height: 16),
    Text(
      '这是内容描述，可以是多行文本。',
      style: TextStyle(fontSize: 16),
    ),
    SizedBox(height: 20),
    ElevatedButton(
      onPressed: () {},
      child: Text('操作按钮'),
    ),
  ],
)
```

### Stack (层叠布局)

允许子组件层叠显示的布局组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| children | List<Widget> | [] | 子组件列表 |
| alignment | AlignmentGeometry | topStart | 对齐方式 |
| fit | StackFit | loose | 适应方式 |
| clipBehavior | Clip | hardEdge | 裁剪行为 |
| textDirection | TextDirection | null | 文本方向 |

**示例：**
```dart
Stack(
  alignment: Alignment.center,
  children: [
    Container(
      width: 200,
      height: 200,
      decoration: BoxDecoration(
        color: Colors.blue,
        borderRadius: BorderRadius.circular(10),
      ),
    ),
    Positioned(
      top: 10,
      right: 10,
      child: IconButton(
        icon: Icon(Icons.close, color: Colors.white),
        onPressed: () {},
      ),
    ),
    Text(
      '层叠文本',
      style: TextStyle(
        color: Colors.white,
        fontSize: 18,
        fontWeight: FontWeight.bold,
      ),
    ),
  ],
)
```

### Flex (弹性布局)

弹性布局组件，Row和Column的基类。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| direction | Axis | horizontal | 布局方向 |
| children | List<Widget> | [] | 子组件列表 |
| mainAxisAlignment | MainAxisAlignment | start | 主轴对齐方式 |
| crossAxisAlignment | CrossAxisAlignment | center | 交叉轴对齐方式 |

**示例：**
```dart
Flex(
  direction: Axis.horizontal,
  mainAxisAlignment: MainAxisAlignment.spaceBetween,
  children: [
    Flexible(
      flex: 1,
      child: Container(
        height: 50,
        color: Colors.red,
        child: Center(child: Text('1')),
      ),
    ),
    Flexible(
      flex: 2,
      child: Container(
        height: 50,
        color: Colors.green,
        child: Center(child: Text('2')),
      ),
    ),
    Flexible(
      flex: 1,
      child: Container(
        height: 50,
        color: Colors.blue,
        child: Center(child: Text('3')),
      ),
    ),
  ],
)
```

### Wrap (流式布局)

自动换行的布局组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| children | List<Widget> | [] | 子组件列表 |
| direction | Axis | horizontal | 主轴方向 |
| alignment | WrapAlignment | start | 主轴对齐方式 |
| spacing | double | 0.0 | 主轴间距 |
| runAlignment | WrapAlignment | start | 交叉轴对齐方式 |
| runSpacing | double | 0.0 | 交叉轴间距 |
| crossAxisAlignment | WrapCrossAlignment | start | 交叉轴对齐 |

**示例：**
```dart
Wrap(
  spacing: 8.0,
  runSpacing: 4.0,
  children: [
    Chip(label: Text('标签1')),
    Chip(label: Text('标签2')),
    Chip(label: Text('标签3')),
    Chip(label: Text('标签4')),
    Chip(label: Text('标签5')),
    Chip(label: Text('标签6')),
  ],
)
```

---

## 表单组件

### TextField (文本输入框)

类似于UniApp的`input`组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| controller | TextEditingController | null | 文本控制器 |
| decoration | InputDecoration | null | 输入装饰 |
| keyboardType | TextInputType | text | 键盘类型 |
| textInputAction | TextInputAction | null | 输入动作 |
| obscureText | bool | false | 是否隐藏文本（密码） |
| maxLines | int | 1 | 最大行数 |
| minLines | int | null | 最小行数 |
| maxLength | int | null | 最大字符数 |
| enabled | bool | true | 是否启用 |
| readOnly | bool | false | 是否只读 |
| autofocus | bool | false | 是否自动聚焦 |
| onChanged | ValueChanged<String> | null | 文本改变回调 |
| onSubmitted | ValueChanged<String> | null | 提交回调 |
| onTap | GestureTapCallback | null | 点击回调 |
| focusNode | FocusNode | null | 焦点节点 |
| style | TextStyle | null | 文本样式 |
| textAlign | TextAlign | start | 文本对齐 |
| textCapitalization | TextCapitalization | none | 文本大小写 |

**键盘类型选项：**
- `TextInputType.text`: 普通文本
- `TextInputType.number`: 数字
- `TextInputType.phone`: 电话号码
- `TextInputType.emailAddress`: 邮箱地址
- `TextInputType.url`: URL地址
- `TextInputType.multiline`: 多行文本

**示例：**
```dart
TextEditingController _textController = TextEditingController();

TextField(
  controller: _textController,
  decoration: InputDecoration(
    labelText: '请输入用户名',
    hintText: '用户名',
    helperText: '用户名长度为3-20个字符',
    prefixIcon: Icon(Icons.person),
    suffixIcon: IconButton(
      icon: Icon(Icons.clear),
      onPressed: () {
        _textController.clear();
      },
    ),
    border: OutlineInputBorder(
      borderRadius: BorderRadius.circular(8),
    ),
    focusedBorder: OutlineInputBorder(
      borderRadius: BorderRadius.circular(8),
      borderSide: BorderSide(color: Colors.blue, width: 2),
    ),
    errorBorder: OutlineInputBorder(
      borderRadius: BorderRadius.circular(8),
      borderSide: BorderSide(color: Colors.red, width: 2),
    ),
  ),
  keyboardType: TextInputType.text,
  textInputAction: TextInputAction.next,
  maxLength: 20,
  onChanged: (value) {
    print('输入内容：$value');
  },
  onSubmitted: (value) {
    print('提交内容：$value');
  },
)
```

### TextFormField (表单文本字段)

带验证功能的文本输入框。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| validator | FormFieldValidator<String> | null | 验证函数 |
| onSaved | FormFieldSetter<String> | null | 保存回调 |
| initialValue | String | null | 初始值 |
| autovalidateMode | AutovalidateMode | disabled | 自动验证模式 |

**示例：**
```dart
TextFormField(
  decoration: InputDecoration(
    labelText: '邮箱地址',
    prefixIcon: Icon(Icons.email),
    border: OutlineInputBorder(),
  ),
  keyboardType: TextInputType.emailAddress,
  validator: (value) {
    if (value == null || value.isEmpty) {
      return '请输入邮箱地址';
    }
    if (!RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$').hasMatch(value)) {
      return '请输入有效的邮箱地址';
    }
    return null;
  },
  onSaved: (value) {
    // 保存邮箱地址
  },
)
```

### Form (表单)

表单容器，用于管理多个表单字段。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| key | GlobalKey<FormState> | null | 表单键 |
| child | Widget | null | 子组件 |
| autovalidateMode | AutovalidateMode | disabled | 自动验证模式 |
| onWillPop | WillPopCallback | null | 返回拦截 |
| onChanged | VoidCallback | null | 表单改变回调 |

**示例：**
```dart
class LoginForm extends StatefulWidget {
  @override
  _LoginFormState createState() => _LoginFormState();
}

class _LoginFormState extends State<LoginForm> {
  final _formKey = GlobalKey<FormState>();
  String _username = '';
  String _password = '';

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            decoration: InputDecoration(
              labelText: '用户名',
              prefixIcon: Icon(Icons.person),
              border: OutlineInputBorder(),
            ),
            validator: (value) {
              if (value == null || value.isEmpty) {
                return '请输入用户名';
              }
              if (value.length < 3) {
                return '用户名至少3个字符';
              }
              return null;
            },
            onSaved: (value) {
              _username = value!;
            },
          ),
          SizedBox(height: 16),
          TextFormField(
            decoration: InputDecoration(
              labelText: '密码',
              prefixIcon: Icon(Icons.lock),
              border: OutlineInputBorder(),
            ),
            obscureText: true,
            validator: (value) {
              if (value == null || value.isEmpty) {
                return '请输入密码';
              }
              if (value.length < 6) {
                return '密码至少6位';
              }
              return null;
            },
            onSaved: (value) {
              _password = value!;
            },
          ),
          SizedBox(height: 24),
          ElevatedButton(
            onPressed: () {
              if (_formKey.currentState!.validate()) {
                _formKey.currentState!.save();
                // 执行登录逻辑
                print('用户名：$_username，密码：$_password');
              }
            },
            child: Text('登录'),
            style: ElevatedButton.styleFrom(
              minimumSize: Size(double.infinity, 50),
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## 选择组件

### Checkbox (复选框)

类似于UniApp的`checkbox`组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| value | bool | null | 选中状态 |
| onChanged | ValueChanged<bool?> | null | 状态改变回调 |
| activeColor | Color | null | 选中时的颜色 |
| checkColor | Color | null | 勾选标记颜色 |
| focusColor | Color | null | 聚焦颜色 |
| hoverColor | Color | null | 悬停颜色 |
| materialTapTargetSize | MaterialTapTargetSize | null | 点击目标大小 |
| visualDensity | VisualDensity | null | 视觉密度 |
| focusNode | FocusNode | null | 焦点节点 |
| autofocus | bool | false | 是否自动聚焦 |
| tristate | bool | false | 是否支持三态 |
| shape | OutlinedBorder | null | 形状 |
| side | BorderSide | null | 边框 |

**示例：**
```dart
class CheckboxExample extends StatefulWidget {
  @override
  _CheckboxExampleState createState() => _CheckboxExampleState();
}

class _CheckboxExampleState extends State<CheckboxExample> {
  bool _isChecked = false;
  bool? _triStateValue;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 普通复选框
        Row(
          children: [
            Checkbox(
              value: _isChecked,
              onChanged: (bool? value) {
                setState(() {
                  _isChecked = value ?? false;
                });
              },
              activeColor: Colors.blue,
              checkColor: Colors.white,
            ),
            Text('同意用户协议'),
          ],
        ),
        // 三态复选框
        Row(
          children: [
            Checkbox(
              value: _triStateValue,
              tristate: true,
              onChanged: (bool? value) {
                setState(() {
                  _triStateValue = value;
                });
              },
            ),
            Text('三态复选框'),
          ],
        ),
      ],
    );
  }
}
```

### CheckboxListTile (复选框列表项)

带标题的复选框组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| value | bool | null | 选中状态 |
| onChanged | ValueChanged<bool?> | null | 状态改变回调 |
| title | Widget | null | 标题 |
| subtitle | Widget | null | 副标题 |
| secondary | Widget | null | 次要组件 |
| isThreeLine | bool | false | 是否三行 |
| dense | bool | null | 是否紧凑 |
| selected | bool | false | 是否选中 |
| controlAffinity | ListTileControlAffinity | platform | 控件位置 |
| autofocus | bool | false | 是否自动聚焦 |
| contentPadding | EdgeInsetsGeometry | null | 内容边距 |
| tristate | bool | false | 是否支持三态 |
| shape | ShapeBorder | null | 形状 |
| tileColor | Color | null | 瓦片颜色 |
| selectedTileColor | Color | null | 选中瓦片颜色 |

**示例：**
```dart
class CheckboxListExample extends StatefulWidget {
  @override
  _CheckboxListExampleState createState() => _CheckboxListExampleState();
}

class _CheckboxListExampleState extends State<CheckboxListExample> {
  List<bool> _selections = [false, false, false];
  List<String> _options = ['选项1', '选项2', '选项3'];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        for (int i = 0; i < _options.length; i++)
          CheckboxListTile(
            title: Text(_options[i]),
            subtitle: Text('这是${_options[i]}的描述'),
            value: _selections[i],
            onChanged: (bool? value) {
              setState(() {
                _selections[i] = value ?? false;
              });
            },
            controlAffinity: ListTileControlAffinity.leading,
            activeColor: Colors.blue,
            secondary: Icon(Icons.info),
          ),
      ],
    );
  }
}
```

### Radio (单选框)

类似于UniApp的`radio`组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| value | T | null | 选项值 |
| groupValue | T | null | 组值 |
| onChanged | ValueChanged<T?> | null | 选择改变回调 |
| activeColor | Color | null | 选中时的颜色 |
| focusColor | Color | null | 聚焦颜色 |
| hoverColor | Color | null | 悬停颜色 |
| materialTapTargetSize | MaterialTapTargetSize | null | 点击目标大小 |
| visualDensity | VisualDensity | null | 视觉密度 |
| focusNode | FocusNode | null | 焦点节点 |
| autofocus | bool | false | 是否自动聚焦 |

**示例：**
```dart
enum Gender { male, female, other }

class RadioExample extends StatefulWidget {
  @override
  _RadioExampleState createState() => _RadioExampleState();
}

class _RadioExampleState extends State<RadioExample> {
  Gender? _selectedGender = Gender.male;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        RadioListTile<Gender>(
          title: Text('男'),
          value: Gender.male,
          groupValue: _selectedGender,
          onChanged: (Gender? value) {
            setState(() {
              _selectedGender = value;
            });
          },
          activeColor: Colors.blue,
        ),
        RadioListTile<Gender>(
          title: Text('女'),
          value: Gender.female,
          groupValue: _selectedGender,
          onChanged: (Gender? value) {
            setState(() {
              _selectedGender = value;
            });
          },
          activeColor: Colors.pink,
        ),
        RadioListTile<Gender>(
          title: Text('其他'),
          value: Gender.other,
          groupValue: _selectedGender,
          onChanged: (Gender? value) {
            setState(() {
              _selectedGender = value;
            });
          },
          activeColor: Colors.purple,
        ),
      ],
    );
  }
}
```

### Switch (开关)

开关组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| value | bool | null | 开关状态 |
| onChanged | ValueChanged<bool> | null | 状态改变回调 |
| activeColor | Color | null | 激活时的颜色 |
| activeTrackColor | Color | null | 激活时轨道颜色 |
| inactiveThumbColor | Color | null | 非激活时按钮颜色 |
| inactiveTrackColor | Color | null | 非激活时轨道颜色 |
| activeThumbImage | ImageProvider | null | 激活时按钮图片 |
| inactiveThumbImage | ImageProvider | null | 非激活时按钮图片 |
| materialTapTargetSize | MaterialTapTargetSize | null | 点击目标大小 |
| dragStartBehavior | DragStartBehavior | start | 拖拽开始行为 |
| focusColor | Color | null | 聚焦颜色 |
| hoverColor | Color | null | 悬停颜色 |
| focusNode | FocusNode | null | 焦点节点 |
| autofocus | bool | false | 是否自动聚焦 |

**示例：**
```dart
class SwitchExample extends StatefulWidget {
  @override
  _SwitchExampleState createState() => _SwitchExampleState();
}

class _SwitchExampleState extends State<SwitchExample> {
  bool _notificationsEnabled = true;
  bool _darkModeEnabled = false;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        SwitchListTile(
          title: Text('推送通知'),
          subtitle: Text('接收应用推送通知'),
          value: _notificationsEnabled,
          onChanged: (bool value) {
            setState(() {
              _notificationsEnabled = value;
            });
          },
          activeColor: Colors.green,
          secondary: Icon(Icons.notifications),
        ),
        SwitchListTile(
          title: Text('深色模式'),
          subtitle: Text('启用深色主题'),
          value: _darkModeEnabled,
          onChanged: (bool value) {
            setState(() {
              _darkModeEnabled = value;
            });
          },
          activeColor: Colors.indigo,
          secondary: Icon(Icons.dark_mode),
        ),
      ],
    );
  }
}
```

### DropdownButton (下拉选择)

下拉选择组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| items | List<DropdownMenuItem<T>> | null | 下拉项列表 |
| value | T | null | 当前值 |
| onChanged | ValueChanged<T?> | null | 值改变回调 |
| hint | Widget | null | 提示文本 |
| disabledHint | Widget | null | 禁用提示 |
| elevation | int | 8 | 阴影高度 |
| style | TextStyle | null | 文本样式 |
| underline | Widget | null | 下划线 |
| icon | Widget | null | 图标 |
| iconDisabledColor | Color | null | 禁用图标颜色 |
| iconEnabledColor | Color | null | 启用图标颜色 |
| iconSize | double | 24.0 | 图标大小 |
| isDense | bool | false | 是否紧凑 |
| isExpanded | bool | false | 是否扩展 |
| itemHeight | double | null | 项目高度 |
| focusColor | Color | null | 聚焦颜色 |
| focusNode | FocusNode | null | 焦点节点 |
| autofocus | bool | false | 是否自动聚焦 |
| dropdownColor | Color | null | 下拉背景颜色 |

**示例：**
```dart
class DropdownExample extends StatefulWidget {
  @override
  _DropdownExampleState createState() => _DropdownExampleState();
}

class _DropdownExampleState extends State<DropdownExample> {
  String? _selectedCity;
  List<String> _cities = ['北京', '上海', '广州', '深圳', '杭州'];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        DropdownButton<String>(
          hint: Text('请选择城市'),
          value: _selectedCity,
          isExpanded: true,
          items: _cities.map((String city) {
            return DropdownMenuItem<String>(
              value: city,
              child: Text(city),
            );
          }).toList(),
          onChanged: (String? newValue) {
            setState(() {
              _selectedCity = newValue;
            });
          },
          underline: Container(
            height: 2,
            color: Colors.blue,
          ),
        ),
        SizedBox(height: 20),
        DropdownButtonFormField<String>(
          decoration: InputDecoration(
            labelText: '选择城市',
            border: OutlineInputBorder(),
          ),
          value: _selectedCity,
          items: _cities.map((String city) {
            return DropdownMenuItem<String>(
              value: city,
              child: Text(city),
            );
          }).toList(),
          onChanged: (String? newValue) {
            setState(() {
              _selectedCity = newValue;
            });
          },
          validator: (value) {
            if (value == null) {
              return '请选择一个城市';
            }
            return null;
          },
        ),
      ],
    );
  }
}
```

---

## 弹窗组件

### AlertDialog (警告对话框)

类似于UniApp的`uni.showModal`。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| title | Widget | null | 标题 |
| titlePadding | EdgeInsetsGeometry | null | 标题边距 |
| titleTextStyle | TextStyle | null | 标题文本样式 |
| content | Widget | null | 内容 |
| contentPadding | EdgeInsetsGeometry | null | 内容边距 |
| contentTextStyle | TextStyle | null | 内容文本样式 |
| actions | List<Widget> | null | 操作按钮 |
| actionsPadding | EdgeInsetsGeometry | null | 操作按钮边距 |
| actionsAlignment | MainAxisAlignment | null | 操作按钮对齐 |
| actionsOverflowAlignment | OverflowBarAlignment | null | 操作按钮溢出对齐 |
| actionsOverflowDirection | VerticalDirection | null | 操作按钮溢出方向 |
| actionsOverflowButtonSpacing | double | null | 操作按钮溢出间距 |
| buttonPadding | EdgeInsetsGeometry | null | 按钮边距 |
| backgroundColor | Color | null | 背景颜色 |
| elevation | double | null | 阴影高度 |
| semanticLabel | String | null | 语义标签 |
| insetPadding | EdgeInsets | null | 插入边距 |
| clipBehavior | Clip | none | 裁剪行为 |
| shape | ShapeBorder | null | 形状 |
| scrollable | bool | false | 是否可滚动 |

**示例：**
```dart
class AlertDialogExample {
  static void showConfirmDialog(BuildContext context) {
    showDialog(
      context: context,
      barrierDismissible: false,                  // 点击灰色背景不关闭
      builder: (BuildContext context) {
        return AlertDialog(
          title: Row(
            children: [
              Icon(Icons.warning, color: Colors.orange),
              SizedBox(width: 8),
              Text('确认删除'),
            ],
          ),
          content: Text('确定要删除这个项目吗？删除后无法恢复。'),
          actions: [
            TextButton(
              onPressed: () {
                Navigator.of(context).pop();       // 关闭弹窗
              },
              child: Text('取消'),
            ),
            ElevatedButton(
              onPressed: () {
                Navigator.of(context).pop();
                // 执行删除操作
                _performDelete();
              },
              style: ElevatedButton.styleFrom(
                backgroundColor: Colors.red,
              ),
              child: Text('删除'),
            ),
          ],
        );
      },
    );
  }

  static void showInfoDialog(BuildContext context) {
    showDialog(
      context: context,
      builder: (BuildContext context) {
        return AlertDialog(
          title: Text('提示信息'),
          content: SingleChildScrollView(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisSize: MainAxisSize.min,
              children: [
                Text('这是一个信息提示对话框。'),
                SizedBox(height: 8),
                Text('可以包含多行内容。'),
                SizedBox(height: 8),
                Text('支持滚动显示长内容。'),
              ],
            ),
          ),
          actions: [
            TextButton(
              onPressed: () {
                Navigator.of(context).pop();
              },
              child: Text('确定'),
            ),
          ],
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(10),
          ),
        );
      },
    );
  }

  static void _performDelete() {
    print('执行删除操作');
  }
}
```

### SimpleDialog (简单对话框)

简单选择对话框。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| title | Widget | null | 标题 |
| titlePadding | EdgeInsetsGeometry | null | 标题边距 |
| titleTextStyle | TextStyle | null | 标题文本样式 |
| children | List<Widget> | null | 子组件列表 |
| contentPadding | EdgeInsetsGeometry | null | 内容边距 |
| backgroundColor | Color | null | 背景颜色 |
| elevation | double | null | 阴影高度 |
| semanticLabel | String | null | 语义标签 |
| insetPadding | EdgeInsets | null | 插入边距 |
| clipBehavior | Clip | none | 裁剪行为 |
| shape | ShapeBorder | null | 形状 |

**示例：**
```dart
class SimpleDialogExample {
  static void showSelectionDialog(BuildContext context) {
    showDialog(                                          //showDialog作为外层
      context: context,
      builder: (BuildContext context) {
        return SimpleDialog(                            // SimpleDialog
          title: Text('选择操作'),
          children: [
            SimpleDialogOption(                        // 由SimpleDialogOption组成
              onPressed: () {
                Navigator.pop(context, '拍照');
              },
              child: Row(
                children: [
                  Icon(Icons.camera_alt),
                  SizedBox(width: 16),
                  Text('拍照'),
                ],
              ),
            ),
            SimpleDialogOption(
              onPressed: () {
                Navigator.pop(context, '从相册选择');
              },
              child: Row(
                children: [
                  Icon(Icons.photo_library),
                  SizedBox(width: 16),
                  Text('从相册选择'),
                ],
              ),
            ),
            SimpleDialogOption(
              onPressed: () {
                Navigator.pop(context, '取消');
              },
              child: Row(
                children: [
                  Icon(Icons.cancel),
                  SizedBox(width: 16),
                  Text('取消'),
                ],
              ),
            ),
          ],
        );
      },
    ).then((value) {
      if (value != null) {
        print('选择了：$value');
      }
    });
  }
}
```

### SnackBar (消息提示)

类似于UniApp的`uni.showToast`。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| content | Widget | null | 内容 |
| backgroundColor | Color | null | 背景颜色 |
| elevation | double | null | 阴影高度 |
| margin | EdgeInsetsGeometry | null | 外边距 |
| padding | EdgeInsetsGeometry | null | 内边距 |
| width | double | null | 宽度 |
| shape | ShapeBorder | null | 形状 |
| behavior | SnackBarBehavior | fixed | 行为模式 |
| action | SnackBarAction | null | 操作按钮 |
| duration | Duration | 4秒 | 显示时长 |
| animation | Animation<double> | null | 动画 |
| onVisible | VoidCallback | null | 可见回调 |
| dismissDirection | DismissDirection | down | 消失方向 |
| clipBehavior | Clip | hardEdge | 裁剪行为 |

**示例：**
```dart
class SnackBarExample {
  static void showSuccessSnackBar(BuildContext context, String message) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Row(
          children: [
            Icon(Icons.check_circle, color: Colors.white),
            SizedBox(width: 8),
            Expanded(child: Text(message)),
          ],
        ),
        backgroundColor: Colors.green,
        duration: Duration(seconds: 3),
        behavior: SnackBarBehavior.floating,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(8),
        ),
        margin: EdgeInsets.all(16),
        action: SnackBarAction(
          label: '确定',
          textColor: Colors.white,
          onPressed: () {
            // 处理确定操作
          },
        ),
      ),
    );
  }

  static void showErrorSnackBar(BuildContext context, String message) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Row(
          children: [
            Icon(Icons.error, color: Colors.white),
            SizedBox(width: 8),
            Expanded(child: Text(message)),
          ],
        ),
        backgroundColor: Colors.red,
        duration: Duration(seconds: 4),
        action: SnackBarAction(
          label: '重试',
          textColor: Colors.white,
          onPressed: () {
            // 处理重试操作
          },
        ),
      ),
    );
  }

  static void showInfoSnackBar(BuildContext context, String message) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(message),
        backgroundColor: Colors.blue,
        duration: Duration(seconds: 2),
      ),
    );
  }
}
```

### BottomSheet (底部弹窗)

底部滑出的弹窗组件。

**示例：**
```dart
class BottomSheetExample {
  static void showModalBottomSheet(BuildContext context) {
    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      backgroundColor: Colors.transparent,
      builder: (BuildContext context) {
        return Container(
          decoration: BoxDecoration(
            color: Colors.white,
            borderRadius: BorderRadius.only(
              topLeft: Radius.circular(20),
              topRight: Radius.circular(20),
            ),
          ),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Container(
                width: 40,
                height: 4,
                margin: EdgeInsets.symmetric(vertical: 8),
                decoration: BoxDecoration(
                  color: Colors.grey[300],
                  borderRadius: BorderRadius.circular(2),
                ),
              ),
              Padding(
                padding: EdgeInsets.all(16),
                child: Text(
                  '选择操作',
                  style: TextStyle(
                    fontSize: 18,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ),
              ListTile(
                leading: Icon(Icons.photo_camera),
                title: Text('拍照'),
                onTap: () {
                  Navigator.pop(context);
                  // 处理拍照
                },
              ),
              ListTile(
                leading: Icon(Icons.photo_library),
                title: Text('从相册选择'),
                onTap: () {
                  Navigator.pop(context);
                  // 处理相册选择
                },
              ),
              ListTile(
                leading: Icon(Icons.file_upload),
                title: Text('上传文件'),
                onTap: () {
                  Navigator.pop(context);
                  // 处理文件上传
                },
              ),
              SizedBox(height: 16),
            ],
          ),
        );
      },
    );
  }

  static void showPersistentBottomSheet(BuildContext context) {
    Scaffold.of(context).showBottomSheet(
      (BuildContext context) {
        return Container(
          height: 200,
          color: Colors.grey[100],
          child: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Text('持久底部弹窗'),
                SizedBox(height: 16),
                ElevatedButton(
                  onPressed: () {
                    Navigator.pop(context);
                  },
                  child: Text('关闭'),
                ),
              ],
            ),
          ),
        );
      },
    );
  }
}
```

---

### 自定义弹窗

~~~dart


~~~



## 容器组件

### Card (卡片)

卡片容器组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| child | Widget | null | 子组件 |
| color | Color | null | 背景颜色 |
| shadowColor | Color | null | 阴影颜色 |
| surfaceTintColor | Color | null | 表面着色 |
| elevation | double | 1.0 | 阴影高度 |
| shape | ShapeBorder | null | 形状 |
| borderOnForeground | bool | true | 边框在前景 |
| margin | EdgeInsetsGeometry | null | 外边距 |
| clipBehavior | Clip | none | 裁剪行为 |
| semanticContainer | bool | true | 语义容器 |

**示例：**
```dart
Card(
  elevation: 4,
  margin: EdgeInsets.all(16),
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.circular(12),
  ),
  child: Padding(
    padding: EdgeInsets.all(16),
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Row(
          children: [
            CircleAvatar(
              backgroundImage: NetworkImage('https://example.com/avatar.jpg'),
              radius: 20,
            ),
            SizedBox(width: 12),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    '用户名',
                    style: TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  Text(
                    '2小时前',
                    style: TextStyle(
                      fontSize: 12,
                      color: Colors.grey,
                    ),
                  ),
                ],
              ),
            ),
            IconButton(
              icon: Icon(Icons.more_vert),
              onPressed: () {},
            ),
          ],
        ),
        SizedBox(height: 12),
        Text(
          '这是卡片的主要内容，可以包含文本、图片等各种组件。',
          style: TextStyle(fontSize: 14),
        ),
        SizedBox(height: 12),
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          children: [
            TextButton.icon(
              icon: Icon(Icons.thumb_up),
              label: Text('点赞'),
              onPressed: () {},
            ),
            TextButton.icon(
              icon: Icon(Icons.comment),
              label: Text('评论'),
              onPressed: () {},
            ),
            TextButton.icon(
              icon: Icon(Icons.share),
              label: Text('分享'),
              onPressed: () {},
            ),
          ],
        ),
      ],
    ),
  ),
)
```

### Expanded (扩展组件)

在Flex布局中扩展子组件的组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| child | Widget | null | 子组件 |
| flex | int | 1 | 扩展比例 |

**示例：**
```dart
Row(
  children: [
    Expanded(
      flex: 1,
      child: Container(
        height: 50,
        color: Colors.red,
        child: Center(
          child: Text(
            '1/4',
            style: TextStyle(color: Colors.white),
          ),
        ),
      ),
    ),
    Expanded(
      flex: 2,
      child: Container(
        height: 50,
        color: Colors.green,
        child: Center(
          child: Text(
            '2/4',
            style: TextStyle(color: Colors.white),
          ),
        ),
      ),
    ),
    Expanded(
      flex: 1,
      child: Container(
        height: 50,
        color: Colors.blue,
        child: Center(
          child: Text(
            '1/4',
            style: TextStyle(color: Colors.white),
          ),
        ),
      ),
    ),
  ],
)
```

### Flexible (弹性组件)

弹性布局组件，允许子组件在可用空间内灵活调整大小。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| child | Widget | null | 子组件 |
| flex | int | 1 | 弹性比例 |
| fit | FlexFit | loose | 适应方式 |

**示例：**
```dart
Row(
  children: [
    Flexible(
      flex: 1,
      fit: FlexFit.tight,
      child: Container(
        height: 50,
        color: Colors.orange,
        child: Center(child: Text('Flexible 1')),
      ),
    ),
    Flexible(
      flex: 2,
      fit: FlexFit.loose,
      child: Container(
        height: 50,
        color: Colors.purple,
        child: Center(child: Text('Flexible 2')),
      ),
    ),
  ],
)
```

### SizedBox (尺寸盒子)

固定尺寸的盒子组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| width | double | null | 宽度 |
| height | double | null | 高度 |
| child | Widget | null | 子组件 |

**示例：**
```dart
Column(
  children: [
    Text('第一行文本'),
    SizedBox(height: 20), // 垂直间距
    Text('第二行文本'),
    SizedBox(height: 10),
    Row(
      children: [
        Text('左侧'),
        SizedBox(width: 30), // 水平间距
        Text('右侧'),
      ],
    ),
    SizedBox(
      width: 200,
      height: 100,
      child: Container(
        color: Colors.blue,
        child: Center(child: Text('固定尺寸容器')),
      ),
    ),
  ],
)
```

### Padding (内边距)

为子组件添加内边距的组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| padding | EdgeInsetsGeometry | null | 内边距 |
| child | Widget | null | 子组件 |

**示例：**
```dart
Padding(
  padding: EdgeInsets.all(16), // 四周16像素内边距
  child: Container(
    color: Colors.blue,
    child: Text('带内边距的容器'),
  ),
)

// 不同方向的内边距
Padding(
  padding: EdgeInsets.only(
    top: 20,
    bottom: 10,
    left: 16,
    right: 16,
  ),
  child: Text('自定义内边距'),
)

// 对称内边距
Padding(
  padding: EdgeInsets.symmetric(
    horizontal: 20, // 水平方向
    vertical: 10,   // 垂直方向
  ),
  child: Text('对称内边距'),
)
```

### Center (居中)

将子组件居中显示的组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| child | Widget | null | 子组件 |
| widthFactor | double | null | 宽度因子 |
| heightFactor | double | null | 高度因子 |

**示例：**
```dart
Center(
  child: Text(
    '居中显示的文本',
    style: TextStyle(fontSize: 18),
  ),
)

// 带尺寸因子的居中
Center(
  widthFactor: 2.0,  // 宽度为子组件的2倍
  heightFactor: 3.0, // 高度为子组件的3倍
  child: Container(
    width: 100,
    height: 50,
    color: Colors.red,
    child: Center(child: Text('居中容器')),
  ),
)
```

### Align (对齐)

按指定对齐方式显示子组件的组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| alignment | AlignmentGeometry | center | 对齐方式 |
| child | Widget | null | 子组件 |
| widthFactor | double | null | 宽度因子 |
| heightFactor | double | null | 高度因子 |

**示例：**
```dart
Container(
  width: 200,
  height: 200,
  color: Colors.grey[200],
  child: Align(
    alignment: Alignment.topRight,
    child: Container(
      width: 50,
      height: 50,
      color: Colors.blue,
      child: Center(child: Text('TR')),
    ),
  ),
)

// 自定义对齐位置
Align(
  alignment: Alignment(0.5, -0.5), // x: 0.5 (右侧), y: -0.5 (上方)
  child: Text('自定义位置'),
)
```

---

## 文本组件

### Text (文本)

类似于UniApp的`text`组件。

**属性：**

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| data | String | null | 文本内容 |
| style | TextStyle | null | 文本样式 |
| strutStyle | StrutStyle | null | 支柱样式 |
| textAlign | TextAlign | null | 文本对齐 |
| textDirection | TextDirection | null | 文本方向 |
| locale | Locale | null | 本地化 |
| softWrap | bool | true | 是否软换行 |
| overflow | TextOverflow | null | 溢出处理 |
| textScaleFactor | double | null | 文本缩放因子 |
| maxLines | int | null | 最大行数 |
| semanticsLabel | String | null | 语义标签 |
| textWidthBasis | TextWidthBasis | parent | 文本宽度基准 |
| textHeightBehavior | TextHeightBehavior | null | 文本高度行为 |

**TextStyle 属性：**

| 属性 | 类型 | 说明 |
|------|------|------|
| color | Color | 文本颜色 |
| fontSize | double | 字体大小 |
| fontWeight | FontWeight | 字体粗细 |
| fontStyle | FontStyle | 字体样式（正常/斜体） |
| letterSpacing | double | 字母间距 |
| wordSpacing | double | 单词间距 |
| textBaseline | TextBaseline | 文本基线 |
| height | double | 行高倍数 |
| decoration | TextDecoration | 文本装饰（下划线等） |
| decorationColor | Color | 装饰颜色 |
| decorationStyle | TextDecorationStyle | 装饰样式 |
| decorationThickness | double | 装饰粗细 |
| fontFamily | String | 字体族 |
| shadows | List<Shadow> | 阴影效果 |

**示例：**

```dart