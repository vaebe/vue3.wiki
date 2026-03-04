# 新增文件：`watch.ts`

## watch 函数签名

```typescript
export function watch(source, cb, options) {
  let { immediate, deep, once } = options || {}
  // ...
}
```

**支持的 source 类型**：

| 类型 | getter 处理 |
|------|------------|
| `ref` | `() => source.value` |
| `reactive` | `() => source`（自动开启 deep） |
| `function` | 直接使用 |

## 核心实现逻辑

```typescript
export function watch(source, cb, options) {
  let { immediate, deep, once } = options || {}

  // 1. once 包装：执行一次后停止
  if (once) {
    const _cb = cb
    cb = (...args) => {
      _cb(...args)
      stop()
    }
  }

  // 2. 根据 source 类型创建 getter
  let getter
  if (isRef(source)) {
    getter = () => source.value
  } else if (isReactive(source)) {
    getter = () => source
    if (!deep) deep = true  // reactive 默认深度监听
  } else if (isFunction(source)) {
    getter = source
  }

  // 3. 深度监听处理
  if (deep) {
    const baseGetter = getter
    const depth = deep === true ? Infinity : deep
    getter = () => traverse(baseGetter(), depth)
  }

  // 4. 创建 effect
  const effect = new ReactiveEffect(getter)
  let oldValue

  // 5. 调度器：依赖变化时执行回调
  function job() {
    const newValue = effect.run()
    cb(newValue, oldValue)
    oldValue = newValue
  }
  effect.scheduler = job

  // 6. 初始化
  if (immediate) {
    job()
  } else {
    oldValue = effect.run()
  }

  // 7. 返回停止函数
  function stop() {
    effect.stop()
  }
  return stop
}
```

## traverse 深度遍历

```typescript
function traverse(value, depth = Infinity, seen = new Set()) {
  // 非对象或层级用尽，直接返回
  if (!isObject(value) || depth <= 0) return value

  // 防止循环引用导致栈溢出
  if (seen.has(value)) return value

  depth--
  seen.add(value)

  // 递归触发每个属性的 getter
  for (const key in value) {
    traverse(value[key], depth, seen)
  }

  return value
}
```

**作用**：递归访问对象的每个属性，触发所有 getter，实现深度依赖收集

---

# 修改文件：`effect.ts`

## 新增 `active` 状态

```typescript
export class ReactiveEffect implements Sub {
  active: boolean = true  // 新增：表示当前是否激活

  run() {
    // 未激活状态，不收集依赖，直接执行 fn
    if (!this.active) {
      return this.fn()
    }
    // ... 正常收集依赖逻辑
  }
}
```

## 新增 `stop()` 方法

```typescript
stop() {
  if (this.active) {
    startTrack(this)   // depsTail = undefined
    endTrack(this)     // 清理所有依赖，设置 active = false
    this.active = false
  }
}
```

**工作原理**：

```
stop() 执行前:
  effect.deps: [ref1] → [ref2] → [ref3]
  ref1.subs → effect
  ref2.subs → effect
  ref3.subs → effect

stop() 执行后:
  effect.deps: undefined (清理完毕)
  ref1.subs: null (effect 被移除)
  ref2.subs: null
  ref3.subs: null
  effect.active = false
```

---

# 修改文件：`reactive.ts`

```typescript
export function isReactive(value) {
  return reactiveSet.has(value)
}
```

用于判断一个值是否是 `reactive` 创建的代理对象。

---

# 完整流程图示

```
┌─────────────────────────────────────────────────────────────┐
│                     watch 执行流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  watch(source, cb, options)                                 │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────────┐                                        │
│  │ 创建 getter     │  ref → () => ref.value                 │
│  │                 │  reactive → () => obj (auto deep)      │
│  │                 │  function → 直接使用                    │
│  └────────┬────────┘                                        │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ deep 处理       │  traverse() 递归触发所有 getter         │
│  └────────┬────────┘                                        │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ 创建 effect     │  scheduler = job                       │
│  └────────┬────────┘                                        │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ 初始化          │  immediate ? job() : effect.run()      │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  返回 stop 函数                                             │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                     依赖变化时                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  source 变化 → trigger → propagate → effect.scheduler()     │
│       │                                                     │
│       ▼                                                     │
│  job()                                                      │
│    │                                                        │
│    ├─→ effect.run() 获取 newValue                          │
│    ├─→ cb(newValue, oldValue) 执行回调                      │
│    └─→ oldValue = newValue 更新旧值                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

# 三种选项的效果

## 1. `immediate` - 立即执行

```javascript
watch(age, (newVal, oldVal) => {
  console.log(newVal, oldVal)  // 立即打印: 0 undefined
}, { immediate: true })
```

## 2. `deep` - 深度监听

```javascript
const state = reactive({ a: { b: 1 } })

watch(state, () => {
  console.log('changed')  // 监听深层变化
}, { deep: true })

state.a.b = 2  // 触发回调
```

## 3. `once` - 只执行一次

```javascript
watch(age, (newVal, oldVal) => {
  console.log(newVal, oldVal)  // 只执行一次
}, { once: true })

age.value++  // 触发
age.value++  // 不触发（已 stop）
```

---

# 总结

| 功能 | 实现方式 |
|------|---------|
| **监听 ref** | getter 返回 `ref.value` |
| **监听 reactive** | getter 返回对象，自动开启 deep |
| **监听函数** | 直接作为 getter |
| **深度监听** | `traverse()` 递归触发 getter |
| **立即执行** | 初始化时调用 `job()` |
| **执行一次** | 包装 cb，执行后调用 `stop()` |
| **停止监听** | `effect.stop()` 清理所有依赖 |