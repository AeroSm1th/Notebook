
# React CSS Modules

## 1\. 核心概念与痛点解决

### 传统 CSS 的问题

在 React 中直接引入普通 CSS 文件 (`import './index.css'`)，所有的类名最终都会被打包到同一个全局 CSS 文件中。

  * 如果组件 A 定义了 `.btn`，组件 B 也定义了 `.btn`，后加载的样式会覆盖前者。
  * 这导致开发者必须想出复杂的命名（如 `ProductList_button_active`）来避免冲突。

### CSS Modules 的解决方案

CSS Modules 不是一个新的 CSS 语法，而是一个**构建工具（Webpack/Vite）的特性**。

  * 它将 CSS 类名**局部作用域化（Locally Scoped）**。
  * 每个组件的 CSS 只对该组件生效，完全不用担心类名冲突。

-----

## 2\. 基础语法与使用步骤

### 步骤 1: 命名文件

文件名必须以 **`.module.css`** 结尾。这告诉构建工具：“请把这个文件当作模块处理，不要作为全局 CSS 注入”。

  * 例如：`PageNav.module.css`

### 步骤 2: 导入样式

在组件中，不是直接 `import` 文件，而是将其导入为一个**对象**。通常命名为 `styles`。

```javascript
// PageNav.js
import styles from "./PageNav.module.css";
```

### 步骤 3: 应用类名

通过 `styles` 对象的属性来访问类名。

```jsx
// PageNav.module.css
/* .nav { ... } */
/* .ctaBtn { ... } */

// PageNav.js
function PageNav() {
  // 使用 JavaScript 对象属性访问
  return (
    <nav className={styles.nav}>
      <ul>
        <li>
           {/* 注意：不再是字符串 "ctaBtn"，而是 styles.ctaBtn */}
          <Link to="/login" className={styles.ctaBtn}>Login</Link>
        </li>
      </ul>
    </nav>
  );
}
```

-----

## 3\. 底层工作原理 (The Mechanism)

当你构建应用时，构建工具（Vite/Webpack）会执行以下转换：

1.  **重命名类名**：它会取原本的类名，加上组件名，再加上一个唯一的哈希值（Hash）。
      * `.btn` -\> `_btn_1a2b3` (类似这样的格式)
2.  **生成映射对象**：它会生成一个 JS 对象映射表。
      * `styles.btn` -\> `"PageNav_btn_x9z8y"`

这意味着你在浏览器 DOM 中看到的类名是 `class="PageNav_btn_x9z8y"`，从而保证了全局唯一性。

-----

## 4\. 进阶用法

### 组合多个类名 (Template Literals)

由于 `className` 属性接受字符串，当需要同时应用多个 Module 类名时，Jonas 推荐使用 **ES6 模板字符串**。

```jsx
// 场景：同时应用 'btn' 和 'primary' 两个样式
<button className={`${styles.btn} ${styles.primary}`}>
  Click me
</button>
```

### 条件样式 (Conditional Styling)

结合三元运算符使用。

```jsx
function Button({ type }) {
  return (
    <button 
      className={`${styles.btn} ${type === 'primary' ? styles.primary : styles.secondary}`}
    >
      Submit
    </button>
  );
}
```

### 全局选择器 (`:global`)

有时你需要在一个 Module 文件中覆盖第三方库的样式（例如 Leaflet 地图），或者定义一个不想被哈希化的全局类名。可以使用 `:global` 伪类。

```css
/* Sidebar.module.css */

.sidebar {
  background-color: darkgray;
}

/* 下面的类名不会被转换，输出依然是 .leaflet-popup-content */
:global(.leaflet-popup-content) {
  font-size: 1.5rem;
}
```

### 结合 SASS

CSS Modules 可以完美配合 SASS 使用。

  * 文件名：`Component.module.scss`
  * 功能：可以使用嵌套、变量、Mixin，同时享受 Module 的作用域隔离。

-----

## 5\. 最佳实践 (Best Practices)

### 1\. 命名规范：CamelCase (驼峰命名法)

这是使用 CSS Modules 时最重要的习惯改变。

  * **传统 CSS**：使用短横线命名 (`.btn-primary`)。
  * **CSS Modules**：推荐使用驼峰命名 (`.btnPrimary`)。

**原因**：
在 JS 中访问属性：

  * 驼峰：`styles.btnPrimary` (清晰、方便)
  * 短横线：`styles['btn-primary']` (繁琐，容易写错)

### 2\. 组件结构对应

Jonas 建议每个组件文件夹包含其专属的 Module 文件，保持文件结构清晰：

```text
/components
  /PageNav
    index.jsx
    PageNav.module.css
```

-----

## 6\. CSS Modules vs 其他方案

| 特性 | 普通 CSS | CSS Modules | CSS-in-JS (Styled Components) |
| :--- | :--- | :--- | :--- |
| **作用域** | 全局 (易冲突) | **局部 (组件级)** | 局部 (组件级) |
| **文件位置** | 外部 .css 文件 | 外部 .module.css 文件 | 直接写在 .js 文件中 |
| **类名可读性** | 清晰 | 带哈希值 (开发环境可配置) | 随机哈希值 |
| **JS 交互** | 难 (依赖 class切换) | 一般 (依赖模板字符串) | **强 (直接传递 props)** |
| **学习曲线** | 低 | **低 (只是多了个 import)** | 中/高 |

### 总结

Jonas 认为 **CSS Modules** 是中型项目的理想选择。它保留了 CSS 的编写习惯（不用学新语法），同时解决了 React 组件化开发中最头疼的样式冲突问题，而且性能极佳（最终也是编译成静态 CSS 文件）。