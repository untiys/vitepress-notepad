### elementui使用问题汇总

##### 1.  使用el-select，需要连同label和value一起获得，但是只能拿到value的问题


![image-20250326154925668](/public/imgs/image-20250326154925668.png)


#####  2.使用el-select进阶写法

```js
功能描述：使用多选功能，并且需要带上label和value，甚至是其他对象，做修改赋值回显功能

正常赋值会出现选项个数出来，但是不显示label名字，也不显示哪个被选中
```

```
解决方法：
	由于value绑定的是一个对象，label是唯一值，所以给el-select 设置value-key="label"
	
	此方法有数组出现label名字重复的情况，可能会造成回显选中的错乱
```

![image-20250401111838673](/public/imgs/image-20250401111838673.png)

##### 3.超复杂表单，实现与解决方案

```
描述：三四十个表单录入选项，而且有几项是根据选择的状态，切换其余选项的

解决方法

封装不同的子组件，分开命名，根据状态判断展示，并且使用v-model在子组件上实现响应式绑定



```

##### 4.el-select赋值操作，回显成功，但是选择输入框不改变，值其实变了

~~~
这种问题一般是由于响应式造成的，围绕此问题解决

解决方案一

赋值操作以后强制刷新
this.$forceUpdate();
 
解决方案二

在赋值时，对产生问题的数据，进行响应式赋值

this.$set(this.fromData,'roleObj',{
      label: rows.roleName,
      value: rows.roleId
})
~~~

5.父子组件双向绑定通信 ,用修饰符.sync ，适用于非input框，比v-model灵活

~~~
<child :title.sync="title">

this.$emit('title:update')  用法和v-model一样
~~~