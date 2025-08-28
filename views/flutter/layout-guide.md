# Flutter 布局指南

## 目录
- [基础容器组件](#基础容器组件)
- [布局组件](#布局组件)
- [文本组件](#文本组件)
- [按钮组件](#按钮组件)
- [输入组件](#输入组件)
- [列表组件](#列表组件)
- [导航组件](#导航组件)
- [装饰组件](#装饰组件)
- [响应式布局](#响应式布局)
- [相对定位](#相对定位)

- [常用样式](#常用样式)

---

## 基础容器组件

### Container
相当于 HTML 的 `<div>`，是最常用的容器组件。

```dart
Container(
  width: 200,
  height: 100,
  color: Colors.blue,
  padding: EdgeInsets.all(10),
  margin: EdgeInsets.all(5),
  child: Text('Hello World'),
)
```

**常用属性：**
- `width` / `height` - 宽度和高度
- `color` - 背景色
- `padding` - 内边距
- `margin` - 外边距
- `decoration` - 装饰效果
- `child` - 子组件

### SizedBox
只设置尺寸的容器，性能更好。

```dart
SizedBox(
  width: 200,
  height: 100,
  child: Text('Hello World'),
)
```

### Padding
只设置内边距的容器。

```dart
Padding(
  padding: EdgeInsets.all(10),
  child: Text('Hello World'),
)
```

---

## 布局组件

### Row
水平排列组件，相当于 CSS 的 `display: flex; flex-direction: row;`

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.center, // 主轴对齐
  crossAxisAlignment: CrossAxisAlignment.center, // 交叉轴对齐
  children: [
    Text('Left'),
    SizedBox(width: 10),
    Text('Right'),
  ],
)
```

**mainAxisAlignment 选项：**
- `MainAxisAlignment.start` - 左对齐
- `MainAxisAlignment.center` - 居中对齐
- `MainAxisAlignment.end` - 右对齐
- `MainAxisAlignment.spaceBetween` - 两端对齐
- `MainAxisAlignment.spaceAround` - 环绕对齐
- `MainAxisAlignment.spaceEvenly` - 均匀分布

### Column
垂直排列组件，相当于 CSS 的 `display: flex; flex-direction: column;`

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: [
    Text('Top'),
    SizedBox(height: 10),
    Text('Bottom'),
  ],
)
```

### Stack
层叠布局，相当于 CSS 的 `position: relative/absolute`

```dart
Stack(
  children: [
    Container(
      width: 200,
      height: 200,
      color: Colors.blue,
    ),
    Positioned(
      top: 10,
      left: 10,
      child: Text('Overlay'),
    ),
  ],
)
```

### Wrap
自动换行的布局。

```dart
Wrap(
  spacing: 10, // 水平间距
  runSpacing: 10, // 垂直间距
  children: [
    Chip(label: Text('Tag 1')),
    Chip(label: Text('Tag 2')),
    Chip(label: Text('Tag 3')),
  ],
)
```

---

## 文本组件

### Text
基础文本组件。

```dart
Text(
  'Hello World',
  style: TextStyle(
    fontSize: 18,
    fontWeight: FontWeight.bold,
    color: Colors.black,
    backgroundColor: Colors.yellow,
  ),
  textAlign: TextAlign.center,
  maxLines: 2,
  overflow: TextOverflow.ellipsis,
)
```

**TextStyle 常用属性：**
- `fontSize` - 字体大小
- `fontWeight` - 字体粗细
- `color` - 字体颜色
- `backgroundColor` - 背景色
- `decoration` - 装饰线
- `letterSpacing` - 字符间距
- `height` - 行高倍数

### RichText
富文本组件。

```dart
RichText(
  text: TextSpan(
    style: TextStyle(color: Colors.black),
    children: [
      TextSpan(text: 'Hello '),
      TextSpan(
        text: 'World',
        style: TextStyle(
          color: Colors.blue,
          fontWeight: FontWeight.bold,
        ),
      ),
    ],
  ),
)
```

---

## 按钮组件

### ElevatedButton
凸起按钮。

```dart
ElevatedButton(
  onPressed: () {
    print('Button pressed');
  },
  style: ElevatedButton.styleFrom(
    backgroundColor: Colors.blue,
    foregroundColor: Colors.white,
    padding: EdgeInsets.symmetric(horizontal: 20, vertical: 10),
  ),
  child: Text('Click Me'),
)
```

### TextButton
文本按钮。

```dart
TextButton(
  onPressed: () {},
  child: Text('Text Button'),
)
```

### IconButton
图标按钮。

```dart
IconButton(
  onPressed: () {},
  icon: Icon(Icons.favorite),
  color: Colors.red,
)
```

---

## 输入组件

### TextField
文本输入框。

```dart
TextField(
  decoration: InputDecoration(
    labelText: 'Username',
    hintText: 'Enter your username',
    border: OutlineInputBorder(),
    prefixIcon: Icon(Icons.person),
  ),
  obscureText: false, // 密码输入时设为 true
  maxLines: 1,
  onChanged: (value) {
    print('Input: $value');
  },
)
```

### TextFormField
带验证的表单输入框。

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: 'Email',
    border: OutlineInputBorder(),
  ),
  validator: (value) {
    if (value == null || value.isEmpty) {
      return 'Please enter your email';
    }
    return null;
  },
)
```

---

## 列表组件

### ListView
滚动列表。

```dart
ListView(
  padding: EdgeInsets.all(10),
  children: [
    ListTile(
      leading: Icon(Icons.person),
      title: Text('Item 1'),
      subtitle: Text('Subtitle'),
      trailing: Icon(Icons.arrow_forward),
    ),
    ListTile(
      leading: Icon(Icons.email),
      title: Text('Item 2'),
    ),
  ],
)
```

### ListView.builder
动态列表。

```dart
ListView.builder(
  itemCount: 100,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text('Item $index'),
    );
  },
)
```

### GridView
网格布局。

```dart
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    crossAxisSpacing: 10,
    mainAxisSpacing: 10,
  ),
  itemCount: 20,
  itemBuilder: (context, index) {
    return Container(
      color: Colors.blue,
      child: Center(child: Text('Item $index')),
    );
  },
)
```

---

## 导航组件

### AppBar
应用栏。

```dart
AppBar(
  title: Text('My App'),
  centerTitle: true,
  backgroundColor: Colors.blue,
  foregroundColor: Colors.white,
  actions: [
    IconButton(
      icon: Icon(Icons.search),
      onPressed: () {},
    ),
  ],
)
```

### BottomNavigationBar
底部导航栏。

```dart
BottomNavigationBar(
  currentIndex: 0,
  onTap: (index) {
    print('Selected index: $index');
  },
  items: [
    BottomNavigationBarItem(
      icon: Icon(Icons.home),
      label: 'Home',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.business),
      label: 'Business',
    ),
  ],
)
```

---

## 装饰组件

### BoxDecoration
容器装饰。

```dart
Container(
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(10),
    border: Border.all(color: Colors.grey),
    boxShadow: [
      BoxShadow(
        color: Colors.grey.withOpacity(0.5),
        spreadRadius: 5,
        blurRadius: 7,
        offset: Offset(0, 3),
      ),
    ],
  ),
  child: Text('Decorated Container'),
)
```

### LinearGradient
线性渐变。

```dart
Container(
  decoration: BoxDecoration(
    gradient: LinearGradient(
      begin: Alignment.topLeft,
      end: Alignment.bottomRight,
      colors: [
        Colors.blue,
        Colors.purple,
      ],
    ),
  ),
  child: Text('Gradient Background'),
)
```

---

## 响应式布局

### MediaQuery
获取屏幕尺寸。

```dart
Widget build(BuildContext context) {
  final screenWidth = MediaQuery.of(context).size.width;
  final screenHeight = MediaQuery.of(context).size.height;
  
  return Container(
    width: screenWidth * 0.8,
    height: screenHeight * 0.5,
    child: Text('Responsive Container'),
  );
}
```

### LayoutBuilder
根据父组件尺寸构建布局。

```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth > 600) {
      return Row(
        children: [
          Expanded(child: Text('Left Panel')),
          Expanded(child: Text('Right Panel')),
        ],
      );
    } else {
      return Column(
        children: [
          Text('Top Panel'),
          Text('Bottom Panel'),
        ],
      );
    }
  },
)
```
## 相对定位和绝对定位
### Positioned （绝对定位组件）

```dart
Positioned(
  left: 100,
  top: 100,
  right: 100,
  bottom: 100,

  child: Text('Positioned Widget'),
)

- 当您需要将一个或多个组件叠加在另一个组件之上，并且需要精确控制它们在 Stack 中的位置时。
- 例如，在图片上添加文本标签、创建浮动按钮、或者实现复杂的层叠 UI。
Stack(
  children: <Widget>[
    Container(
      width: 200,
      height: 200,
      color: Colors.blue,
    ),
    Positioned(
      top: 20,
      left: 50,
      child: Container(
        width: 100,
        height: 100,
        color: Colors.red,
        child: Text('Hello'),
      ),
    ),
  ],
)
```
### Transform.translate （相对定位组件）
```dart
Transform.translate 不会改变组件的布局，它只是在绘制阶段对组件进行视觉上的偏移。
这意味着即使组件被平移了，它仍然会占据其原始位置的布局空间，
并且其原始位置仍然会影响其他组件的布局

Container(
  width: 200,
  height: 200,
  color: Colors.blue,
  child: Transform.translate(
    offset: Offset(50, 20), // 向右平移50，向下平移20,为负数相反
    child: Container(
      width: 100,
      height: 100,
      color: Colors.red,   //背景色
      child: Text('World'),
    ),
  ),
)
```


---

## 常用样式

### EdgeInsets
边距设置。

```dart
// 四个方向都是 10
EdgeInsets.all(10)

// 分别设置四个方向
EdgeInsets.only(
  left: 10,
  top: 20,
  right: 15,
  bottom: 25,
)

// 水平和垂直方向
EdgeInsets.symmetric(
  horizontal: 10,
  vertical: 20,
)
```

### BorderRadius
圆角设置。

```dart
// 四个角都是 10
BorderRadius.circular(10)

// 分别设置四个角
BorderRadius.only(
  topLeft: Radius.circular(10),
  topRight: Radius.circular(20),
  bottomLeft: Radius.circular(15),
  bottomRight: Radius.circular(25),
)
```

### Colors
颜色设置。

```dart
// 预定义颜色
Colors.blue
Colors.red
Colors.green

// 自定义颜色
Color(0xFF2196F3) // ARGB 格式
Color.fromRGBO(33, 150, 243, 1.0) // RGBA 格式

// 透明度
Colors.blue.withOpacity(0.5)
```

### 常用尺寸
```dart
// 屏幕尺寸
MediaQuery.of(context).size.width
MediaQuery.of(context).size.height

// 安全区域
MediaQuery.of(context).padding.top
MediaQuery.of(context).padding.bottom

// 状态栏高度
MediaQuery.of(context).padding.top
```

---

## 最佳实践

1. **使用 const 构造函数**提高性能
2. **合理使用 SizedBox**避免不必要的 Container
3. **使用 Flexible 和 Expanded**处理弹性布局
4. **避免嵌套过深**的 Widget 树
5. **使用 ListView.builder**处理大量数据
6. **合理设置 key**用于 Widget 识别

---

