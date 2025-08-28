### vue3用法

##### v-model双向绑定到子组件上

3.4版本以后增加 **defineModel** 用法

~~~html
<!-- Parent.vue -->
<template>
<Child v-model="countModel" />
<template>
    
<script setup>
const countModel = ref(0)
</script>


<!-- Child.vue -->
<script setup>
const model = defineModel()
function update() {model.value++}
</script>

<template>
  <div>Parent bound v-model is: {{ model }}</div>
  <button @click="update">Increment</button>
</template>
~~~

~~~html
绑定多个model
<!-- Parent.vue -->
<Child v-model:abc="userName" v-model:xyz="password"/>

<!-- Child.vue -->
<script setup>
    const username = defineModel('abc', { default: "user" })
    const password = defineModel('xyz')
</script>

<template>
    <input type="text" v-model="username" />
    <input type="password" v-model="password" />
</template>
~~~


**3.4之前的写法**

~~~html
<!-- Parent.vue -->
<Child
  v-model="foo"
  @update:modelValue="$event => (foo = $event)"
/>

<!-- Child.vue -->
<script setup>
const props = defineProps(['modelValue'])
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <input
    :value="modelValue"
    @input="emit('update:modelValue',$event.target.value)"
  />
</template>
~~~

**绑定多个model**

~~~html
<!-- Parent.vue -->
<Child v-model:abc="userName" v-model:xyz="password"/>

<!-- Child.vue -->
<template>
  <div class="box">
    <input 
       type="text" 
       :value="abc" 
       @input="emit('update:abc',$event.target.value)"
    >
    <input 
       type="password" 
       :value="xyz" 
       @input="emit('update:xyz',$event.target.value)"
    >
  </div>
</template>

<script setup lang="ts">
  defineProps(['abc','xyz'])
  const emit = defineEmits(['update:abc','update:xyz'])
</script>
~~~

##### 使用mitt做非父子组件通信，原理是事件总线

~~~js
npm i mitt

新建emitter.js文件

import mitt from "mitt"; // 引入mitt 

const emitter = mitt() // 创建emitter

export default emitter // 暴露mitt



import emitter from "@/utils/emitter";
import { onUnmounted } from "vue";

// 绑定事件
emitter.on('send-toy',(value)=>{
  console.log('send-toy事件被触发',value)
})

onUnmounted(()=>{
  emitter.off('send-toy') // 解绑事件
})



import emitter from "@/utils/emitter";

function sendToy(){
  emitter.emit('send-toy', toy.value) // 触发事件
}


~~~

##### toString 和  toLocaleString使用小技巧

```js
a = 123456789
a.toLocaleString()

会转化成 '123,456,789'


toString()：把数组转换为字符串，并返回结果，每一项以逗号分割。
toLocalString()：把数组转换为本地数组，并返回结果。

a = [1,6,9]

a.toLocalString()   // '1,6,9'

# 效果等于join(',')

```