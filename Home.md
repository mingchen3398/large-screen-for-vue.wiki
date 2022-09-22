# large-screen-for-vue

## 安装
```
npm install large-screen-for-vue -s
或者
yarn add large-screen-for-vue
```

### 使用
main.js
```
import scaleContainer from 'large-screen-for-vue'
Vue.use(scaleContainer)
```
需要使用的组件
App.vue
```html
<scale-container>
// todo
</scale-container>
```

### 注意事项
组件使用不要使用小驼峰写法
```html
<scaleContainer/> x

<scale-container /> √
```

