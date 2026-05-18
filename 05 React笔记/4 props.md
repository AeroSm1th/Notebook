# React 核心概念：Props 

**Props** 是 React 组件之间沟通的桥梁。如果没有 Props，组件就是一个个孤岛；有了 Props，它们就能连接成一个有机的整体。

## 1. 什么是 Props？

- **定义**：Props 是 "Properties"（属性）的缩写。
- **作用**：它是父组件向子组件传递数据的机制（**单向数据流**）。
- **本质**：
  - 在 **JSX** 中：它看起来像 HTML 标签的**属性**（如 `src`, `href`）。
  - 在 **JS** 中：它对应组件函数的**参数**（Arguments）。

> **形象比喻**：组件就像一个函数，Props 就是传给这个函数的参数。
>
> ```
> UI = Component(Props)
> ```

## 2. Props 的运作流程 

你代码中的注释总结得很好，我们将其标准化：

### 第 1 步：父组件“发货”

在父组件（`Menu`）中调用子组件时，**以键值对的形式传递数据**。

```react
// 数字类型通常要用 {} 包裹，字符串可以直接用 ""
<Pizza
  name="Pizza Spinaci"
  price={10} 
  ingredients="Tomato, mozarella..."
/>
```

### 第 2 步：子组件“收货” 

React 会自动将所有传递的属性打包成一个**对象**（通常命名为 `props`），传给子组件函数。

```react
function Pizza(props) {
  // props 对象的样子：
  // {
  //   name: "Pizza Spinaci",
  //   price: 10,
  //   ingredients: "..."
  // }
  return <h3>{props.name}</h3>;
}
```

------

## 3. 进阶技巧：解构赋值 

在现代 React 开发中，我们很少一直写 `props.name`, `props.price`。我们通常直接在参数里拆包，这样代码更干净。

**你的写法 (传统):**

```react
function Pizza(props) {
  return <h3>{props.name}</h3>;
}
```

**推荐写法 (解构):**

```react
// 直接把需要的属性提取出来
function Pizza({ name, ingredient, photoName, price }) {
  return (
    <div className="pizza">
      <img src={photoName} alt={name} />
      <div>
        <h3>{name}</h3>
        <p>{ingredient}</p>
        <span>{price}</span>
      </div>
    </div>
  );
}
```

------

## 4. 核心规则：Props 是只读的 

这是 React 的铁律：**组件绝对不能修改自己的 Props。**

- **Props** 是**外部**传进来的数据（老板给你的指令）。
- **State** 是**内部**管理的数据（你自己的记事本）。

如果你尝试在子组件里写 `props.name = "New Name"`，React 会报错。这保证了**单向数据流**的稳定性：数据只能从上往下流，不能逆流而上。

------

## 5. 代码优化：结合 `pizzaData` 数组

你代码底部定义了 `pizzaData` 数组，但在 `Menu` 组件里还是手动写了三个 `<Pizza />`。我们可以利用 Props 结合列表渲染，让代码更智能。

```react
function Menu() {
  const pizzas = pizzaData; // 获取底部的数据

  return (
    <main className="menu">
      <h2>Our Menu</h2>
      <ul className="pizzas">
        {/* 使用 map 遍历数据，自动生成组件 */}
        {pizzas.map((pizza) => (
          // 这里的 pizzaObj 就是我们传下去的 prop
          <Pizza 
            name={pizza.name} 
            ingredient={pizza.ingredients}
            photoName={pizza.photoName}
            price={pizza.price}
            key={pizza.name} // 列表渲染必须有 key
          />
        ))}
      </ul>
    </main>
  );
}
```

------

### 👨‍✈️ 领航员的总结

| **概念**     | **说明**                                               |
| ------------ | ------------------------------------------------------ |
| **方向**     | **父组件 ➡️ 子组件** (向下传递)                         |
| **类型**     | 任何 JS 数据 (数字, 字符串, 对象, 数组, 函数, 甚至JSX) |
| **可变性**   | **只读 (Immutable)**。子组件不能修改 Props。           |
| **对应关系** | HTML 属性 ➡️ 组件 Props ➡️ 函数参数                      |

你的笔记其实已经抓住了核心，现在加上**“解构赋值”**和**“数据驱动列表”**这两个概念，你就掌握了 React 组件交互 80% 的场景了！

**下一步建议**：你提到“State 是组件内部可更新的数据”，这正是 React 交互的灵魂。需要我为你演示如何给 Pizza 添加一个“点击订购”的状态功能吗？