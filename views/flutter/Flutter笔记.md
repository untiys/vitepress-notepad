## 初始化环境

~~~bash
#选择运行环境
window下的安卓
fluttersdk下载  找历史版本
# 第一步
下载安装包，解压要对应文件

#第二步
配置环境变量，可以配置到用户变量，也可以配置到系统变量（给所有用户配置）
path变量 下增加 D:\flutter\bin 路径

#新建两个变量，解决国内访问资源慢的问题
变量名 PUB_HOSTED_URL
变量值 https://pub.flutter-io.cn

变量名 FLUTTER_STORAGE_BASE_URL
变量值 https://storage.flutter-io.cn

#检查是否配置成功
cmd下 echo %PUB_HOSTED_URL%  
echo %FLUTTER_STORAGE_BASE_URL%

#下载 android studio 


~~~

## 排查运行时的错误

~~~bash
#验证存在运行哪些缺失的东西
flutter doctor

#清理并重新构建
flutter clean

#清除gradlew缓存
cd android
.\gradlew clean

# 下载 packages
flutter pub get

#选择运行环境
flutter run -d chrome

~~~

## 升级版本

~~~bash
#检查版本依赖，安装指定版本
flutter pub outdated
~~~



### 打开 android studio 根据提示勾选对应命令下载 ![image-20250726154122574](/public/imgs/image-20250726154122574.png)

运行 flutter doctor --android-licenses

### flutter常用执行的命令

~~~bash
#查看支持的运行环境
flutter devices

#运行项目
flutter run

#热重启，等于刷新页面
点击控制台，shift+R

#热重载
点击控制台，shift+r

#选择运行到哪个环境
flutter run -d windows //运行到桌面

#下载依赖
flutter pub get
~~~



## FVM多版本开发

### 安装choco

~~~bash
#管理员PowerShell运行一下命令

Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

#检查是否安装成功
choco -v   // 当前是2.5.0版本

#常用指令
choco list -li 查看本地安装的软件

choco search nodejs 查找安装包

choco install sublimetext3 下载

choco uninstall sublimetext3 卸载

choco upgrade sublimetext3 更新（update）
~~~

### 安装FVM

~~~BASH
#安装
choco install fvm

# 安装当前最新的 stable 版本
fvm install stable   

#安装指定版本
fvm install 3.22.2

# 从fvm中删除指定的flutter版本
fvm remove 3.22.2

# 查看当前安装的flutter版本列表
fvm list

#全局使用 指定版本
fvm global 3.22.2

# 当前项目使用 指定版本
fvm use 3.7.12

# 查看当前项目使用的flutter 版本
fvm flutter —-version  

# 使用当前项目指定的flutter版本运行
# 直接使用flutter run，用的是全局设定的flutter版本
fvm flutter run

#-v是查看运行时详细的报错信息
fvm flutter run -v
~~~

### 查看运行报错

~~~bash
#每次运行项目，清除一下缓存
fvm flutter clean
#查看项目环境配置
fvm flutter doctor -v

#需要接收android许可证
fvm flutter doctor --android-licenses


~~~



## 创建方式（gradle国内镜像）

~~~bash
# mac只能通过命令行创建，使用xcode开发

# window用android studio 安装或者使用命令行，命令行改包名比较麻烦，建议用as创建 

#gradle 使用镜像
https\://mirrors.cloud.tencent.com/gradle/gradle-8.12-all.zip
~~~


## 代码块以及自定义组件创建

~~~css
 #代码块 快捷命令  补全插件的命令
state

#自定义组件需要继承StatelessWidget和StatefulWidget
#StatelessWidget 静态
#StatefulWidget  动态组件
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
  #Center是居中组件
    return Center(
      child: Text(
        '自定义组件',
        style: TextStyle(fontSize: 40, color: Color.fromRGBO(255, 255, 0, 0.5)),
      ),
    );
  }
}
~~~

## Scaffold 配置tabBar ,appRar,drawer

~~~dart
// 可以配置页面底部tabbar 
bottomNavigationBar:{
    iconSize      
    type :bottomNavigationBar.fixed //大于三个菜单需要配置      
    fixedColor    //选中颜色    
	currentIndex //默认选中
	onTap：(index){
		setState((){
			_currentIndex = index
		})
	}      //点击事件
    items   //底部有几个菜单
	floatingActionButton:Container(   //配置咸鱼中间按钮的大按钮 ，浮动按钮
    
    )，
    floatingActionButtonLoaction：floatingActionButtonLoaction.centerDocked //浮动按钮位置    
}

// drawer 抽屉组件
drawer：Drawer(    // 左划抽屉  
	child:Container(
    	child: DrawerHeader(        // 抽屉组件的头部，
            decoration:BoxDecoration(
                color              // 背景颜色
            )
        	child:Text('头部')
        )
    )
    
)
endDrawer         // 右划抽屉 

//可以配置头部栏bar  appBar
appBar:AppBar(
	leading          //前置图标
    title            // 标题
    actions:[        // 右侧icon 列表
        
    ]，
    theme            // 配置主题，标题居中
    bottom:TabBar(
    	controller
        tabs:[
            Tab(child:Text('热门')) // 顶部下面导航
        ]
    )，
    body:TabBarView(    //展示页面
        controller      // 和 TabBar 的controller一致
    	children:[]
    )     
)    
    
~~~



## `Container`容器组件

~~~dart
Container(
    alignment:Alignment.center  //配置容器内元素的方位 topLeft topCenter topRight  ...
	width:100,                  //宽度高度
    height:100，
    margin: EdgeInsets.all(10)   // margin  fromLTRB(0，10，20，0) 左上右下
    padding: EdgeInsets.fromLTRB(10,0,0,0) //padding 
    
    transform:Matrix4.translationValues(40,0,0)  //位移 x ,y ,z轴 可为正负
    
    decoration:BoxDecoration( 
        
        image DecorationImage(    // 背景图片
        	image:NetworkImage('url'),
            fit: Box.cover   
        )                   
    	color:Colors.red         // 背景颜色
        border：Border.all(
        	color:               // 边框颜色
            width:1              // 边框宽度
        )，
        borderRadius:BorderRadius.circular(100)， // 配置圆角
        boxShadow:[              // 阴影效果
          BoxShadow:(
          	color
            blurRadius:10，
            offset               // 阴影偏移
          )  
        ],
        
        gradient:LinearGradient( // 背景线性渐变色（从左到右渐变）  RadialGradient 径向渐变（从中间向外渐变）
        	colors:[
                Colors.red,
                Colors.yellow
            ]
        )
    )，
    child:  // 放子组件
)
~~~

## `Text`文本组件

~~~dart
Text(
	'文本内容',
    textAlign: TextAlign.left // 文本对齐方式 center left right justfy（两端对齐）
    maxLines:2                // 最大行数，搭配overflow使用

    overflow:TextOverflow.ellipsis   //溢出显示省略号
    
    style:TextStyle(               //文本样式
    	fontSize:10,
        fontWeight:FontWeight.w900,
        color:Colors.red,
        fontStyle: FontStyle.italic   //设置 斜体
        letterSpacing:2            // 字间距
        decoration: TextDecoration.underline,  //文字下划线
        decorationColor:Colors.red      //下划线颜色
        decorationStyle: TextDecorationStyle.dashed  //虚线
    )
)
~~~

## `RichText`富文本

## TextField 文本输入框

## snackBar 顶部消息提醒

## Image

~~~dart
Image.network('url',
              scale:2  //缩小图片
              alignment: Alignment.centerLeft
              fit: BoxFit.fill  // 图片充满容器会拉伸变形 .cover充满，裁切多余部分 fitWidth                                   宽度充满  fitHeight 高度充满
              repeat: ImageRepeat.repeat   //平铺 repeatX  repeatY  x轴，y轴平铺
              
              
             )
    
Image.assets()
~~~

## `ClipOval` 圆形图片

~~~dart
ClipOval(
	child: Image.network('url'，width,height)
)
~~~

## `CircleAvatar` 实现圆形图片

~~~dart
CircleAvatar(
    radius:10,              //半径 可选
	backgroundImage:Image.network('url'，width,height)
)
~~~



## 行和列，换行布局

### `Column`

~~~dart
Column(
    mainAxisAlignment    //竖轴
    crossAxisAlignment   // 横轴
	children:[
        a(),
        b()
    ]
)
~~~

### `Row`

~~~dart
Row(                                           // 根据外层的盒子宽高排列
    mainAxisAlignment:MainAxisAlignment.end  //主轴排列顺序  // 两端对齐，居中对齐，平均对齐
    crossAxisAlignment:CrossAxisAlignment.center//竖轴
	children:[
        a(),
        b()
    ]
)
~~~

### `Wrap` 换行

~~~dart
~~~



## `SizedBox`

~~~dart
SizedBox(height:20) // 高20的透明盒子
~~~

## `AspectRatio` 宽高比（常搭配图片使用）

~~~dart
AspectRatio(
	aspectRatio:16/9,   盒子宽高比
    child:Image.network('url',fit:BoxFit.cover)
)
~~~

## icon图标

### Icon（内置图标）和自定义图标

~~~dart
Icon(
	Icons.home,         //内置图标
    size:50          
    color: Colors.red
)
    
//自定义图标
    
 // 1.根目录下创建fonts文件夹，将对应json和ttf放进去    
flutter:
  fonts:
    - family: CustomIcons
      fonts:
        - asset: fonts/custom_icons.ttf
            
            
// 2.创建图标统一管理类文件,方便复用
class CommonIcons{
	static const IconData home = IconData(
    	0x3447     // 0x 开头代表16进制  3347 是下载图标的unicode
        
        fontFamily:'CustomIcons'   // 在配置文件配置的family名字
    )                 
}            
            
// 3.在组件里使用
	Icon(CommonIcons.home)
        
// 也可直接引入
    Icon(IconData(0x3347,fontFamily:'CustomIcons'))
           
~~~

### `ImageIcon` 使用本地图片当作图标

~~~dart
flutter:
  assets:
    - assets/icons/custom_icon.png
//本地图标
ImageIcon(
  AssetImage('assets/icons/custom_icon.png'),
  size: 50.0,
  color: Colors.blue,
)
// 网络图标        
ImageIcon(
  NetworkImage('https://example.com/my_icon.png'),
  size: 50.0,
  color: Colors.green,
)
~~~

### `IconButton` 按钮图标组件

~~~dart
IconButton(
  icon: Icon(Icons.add), // 图标
  color: Colors.blue,    // 图标颜色
  iconSize: 30.0,        // 图标大小
  tooltip                // 鼠标悬停或长按时显示的提示信息
  onPressed: () {        // 点击事件
    print('图标按钮被点击');
  },
)

~~~

## 布局

### `ListView` 垂直列表布局（滚动列表）

~~~dart
// ListView里设置宽度没有效果，是自适应的，
//         设置成水平列表高度自适应，宽度可以指定

水平布局可以放在SizedBox()里

ListView(
    scrollDirection:Axis.horizontal  // 水平列表    
    padding                          //padding
	children:[
        ListTile(                     // 列表  只能用作一行展示
            leading:配置图片或者图标，   // 前置标签或者图标
            trailing:Icon()          // 后置标签或者图标
            title:Text('sss')，       // 文本
            subtitle                  // 二级文本
            
        ),      
        Divider()                            //下划线
                             
    ]
)
   
    
~~~

### `GridView ` 网格布局

~~~dart
// count 方式
GridView.count(
    padding                   
	crossAxisCount:4,         // 列数   相当于变相设置-元素宽度
    crossAxisSpacing:10       // 列间距
    mainAxisSpacing: 10       // 行间距
    childAspectRatio:1        // 宽高比 当于变相设置-盒子高度
    children: [
        
    ]
)
    

// extend 方式     
GridView.extent(
	maxCrossAxisExtent:50     // 横轴子元素的最大长度，代替列数
)
~~~

### `flex` 弹性布局

~~~dart
// 方式一 ，使用ROW和Column 控制方向
ROW(
	children:[
        Expanded(           //flex布局 
        	child:,         //子元素设置宽度是没用效果的
            flex:1        
        ),
         Expanded(
        	child:, 
            flex:2          //占两份
        )
    ]
)

// 方式二 ，使用 Flex 控制    
Flex(
	direction:Axis.horizontal,   // 调整方向
    children:[
        Expanded(           //flex布局 
        	child:,         //子元素设置宽度是没用效果的
            flex:1        
        ),
         Expanded(
        	child:, 
            flex:2          //占两份
        )
    ]
)    
    
~~~

### `stack` 层叠组件--绝对定位

~~~dart
Stack(                                 // 相对父级盒子定位 
	children:[
        Positioned(                    // 设置偏移位置
            left:0,
            bottom:0
            width ：size.width         // 设置子元素的宽高,不支持double.infinity
            height                   
        	child:Container(           // 需要偏移的元素
            	height:100,
                width:100,
                color:Colors.red
            )
        ),
        Text('文本')
    ]
)
~~~

## 按钮组件

### `ElevatedButton` 普通按钮

~~~dart
ElevatedButton(
	onPressed(){},      //点击事件
    style:ButtonStyle(
        shape:              // 设置边框弧度
    	backgroundColor     // 按钮背景颜色
        foregroundColor     // 文字和图标颜色
    ),
    child:Text('普通按钮')
)
    
ElevatedButton.icon(    //带图标和文字按钮， 文本按钮和边框按钮都一样用法
	onPressed:(){},
    icon,
    label:
)
    
// 按钮根据外面 Contianer 的宽高自适应，可调整大小    
~~~

### `TextButton` 文本按钮

~~~dart
TextButton(
	onPressed(){},      
    child:Text('文本按钮')
)
~~~

### `OutlinedButton` 边框按钮

~~~dart
OutlinedButton(          //空心，只有边框
    style:ButtonStyle(
        side：Material...            //修改边框颜色
    )
	onPressed(){},      
    child:Text('边框按钮')
)
~~~

### `IconButton` 图标按钮(只有图标，可点击)

~~~dart
IconButton(          
	onPressed(){},      
    icon:Icon()         
)
~~~

## 封装缓存组件KeepAlive

~~~
~~~

## 路由

### 配置路由风格一致性（ios动画和安卓动画）

~~~dart
安卓引入cupertino.dart 代替meterial.dart 
~~~



### 普通路由 -传值

~~~dart

1.需要事先引入要跳转的页面
    import  '../xxx'
2.Navigator.of(context).push(    //跳转
	MaterialPageRoute(
    	builder:(){
            return xxx()
        }
    )
)   
    
Navigator.of(context).push   // 返回上一页   
    
Navigator.of(context).pushReplacementNamed('/home')    //替换路由   
// 替换的路由，会缺少一步，下个页面返回到上个页面，不会返回本页面    
~~~

### 命名路由-传值

~~~dart
1.main页面配置好路由

  Navigator.pushNamed(context,'/home')  
    
2.onGenerateRoute           //统一配置传值，固定写法，子页面接收传值    
~~~



## 获取屏幕宽度

~~~dart
final size = MediaQuery.of(context).size
~~~





## 数组写法

~~~dart
List<string> arr              // 类似ts，定义数组类型，保存字符串

List<Wiget> _initListData(){
    var list =  listData.map((val){   //数组的map方法  返回的是 (a,b,c,d) 格式，需要转为list
        return ListTile(
            ...
        )
	})
    return list.toList()              //将map返回值 转为数组
}

list.add()        //添加
~~~

### 动态列表

~~~dart
//除了for循环和map循环，还可以使用 listView.builder

listView.builder(
	itemCount:list.lenght
    itemBuilder:(context,index){
        return ListTile(
        	title:Text(list[index])
        )
    }
)  
~~~



## 状态管理工具 getx

~~~dart

~~~



