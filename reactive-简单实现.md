# 1. `reactive.ts` - 响应式对象创建

```typescript
export function reactive(target) {
  return createReactiveObject(target)
}

const reactiveMap = new WeakMap()  // target → proxy 映射
const reactiveSet = new WeakSet()  // 存储已创建的 proxy

export function createReactiveObject(target) {
  // 1. 非对象直接返回
  if (!isObject(target)) return target

  // 2. 避免对 proxy 再次代理
  if (reactiveSet.has(target)) return target

  // 3. 复用已创建的 proxy
  const existingProxy = reactiveMap.get(target)
  if (existingProxy) return existingProxy

  // 4. 创建代理
  const proxy = new Proxy(target, mutableHandlers)
  reactiveMap.set(target, proxy)
  reactiveSet.add(proxy)

  return proxy
}
```

**设计要点**：
- `reactiveMap`：避免对同一个对象重复创建 proxy
- `reactiveSet`：避免对 proxy 对象再次代理（`reactive(reactive(obj))` 应该返回原 proxy）

---

# 2. `baseHandlers.ts` - Proxy 拦截器

```typescript
export const mutableHandlers = {
  get(target, key, receiver) {
    track(target, key)  // 收集依赖

    const res = Reflect.get(target, key, receiver)

    // 处理 ref 字段：自动解包
    if (isRef(res)) return res.value

    // 处理嵌套对象：深层响应式
    if (isObject(res)) return reactive(res)

    return res
  },

  set(target, key, newValue, receiver) {
    const oldValue = Reflect.get(target, key, receiver)
    const res = Reflect.set(target, key, newValue, receiver)

    // 处理旧值是 ref 的情况
    if (isRef(oldValue) && !isRef(newValue)) {
      oldValue.value = newValue
      return res
    }

    // 值变化时触发更新
    if (hasChanged(oldValue, newValue)) {
      trigger(target, key)
    }

    return res
  },
}
```

**关键逻辑**：

| 场景 | 处理方式 |
|------|---------|
| `obj.refField` | ref 自动解包，返回 `.value` |
| `obj.nestedObj` | 深层响应式，返回 `reactive(nestedObj)` |
| `obj.refField = newValue` | 同步更新原 ref 的 value |
| 值相同时 | 不触发更新 |

---

# 3. `dep.ts` - 对象属性的依赖管理

```typescript
const targetMap = new WeakMap()
// 结构: target → { key → Dep } → { subs → Link → ... }

export function track(target, key) {
  if (!activeSub) return

  let depsMap = targetMap.get(target)
  if (!depsMap) {
    depsMap = new Map()
    targetMap.set(target, depsMap)
  }

  let dep = depsMap.get(key)
  if (!dep) {
    dep = new Dep()
    depsMap.set(key, dep)
  }

  link(dep, activeSub)  // 复用 system.ts 的链表逻辑
}

export function trigger(target, key) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return

  const dep = depsMap.get(key)
  if (!dep) return

  propagate(dep.subs)  // 复用 system.ts 的传播逻辑
}
```

**数据结构**：

```
targetMap (WeakMap)
    │
    └── obj1 (Map)
          ├── "name" → Dep { subs → Link → ... }
          └── "age"  → Dep { subs → Link → ... }
```

---

# 修改文件

## 1. `ref.ts` - 增强 ref 功能

```typescript
// getter：深层响应式
get value() {
  if (activeSub) trackRef(this)
  return this._value
}

// setter：值变化检测 + 深层响应式
set value(newValue) {
  if (hasChanged(newValue, this._value)) {
    this._value = isObject(newValue) ? reactive(newValue) : newValue
    triggerRef(this)
  }
}
```

**增强点**：
- `ref({ a: 1 })` 会自动转为 `reactive({ a: 1 })`
- 只在值真正变化时才触发更新

---

## 2. `shared/index.ts` - 新增工具函数

```typescript
export const hasChanged = (newValue, oldValue) => 
  !Object.is(newValue, oldValue)
```

使用 `Object.is` 精确比较（能区分 `NaN` 和 `-0`）

---

## 新增示例 `demo-05.html`

```javascript
const obj = reactive({
  age: 0,
  c: { a: 1 },      // 嵌套对象，深层响应式
  b: ref(1)         // ref 字段，自动解包
})

effect(() => {
  console.log('effect 1 value====', obj.c.a)  // 访问嵌套属性
})

setTimeout(() => {
  obj.c.a = 10  // 触发更新
}, 1000)
```

---

### 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      响应式系统架构                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   reactive(obj)  ──→  Proxy(target, mutableHandlers)       │
│                          │                                  │
│                          ▼                                  │
│   ┌──────────────────────────────────────────────┐          │
│   │              baseHandlers                    │          │
│   │  get: track() + ref解包 + 深层响应式          │          │
│   │  set: ref同步 + hasChanged + trigger()       │          │
│   └──────────────────────────────────────────────┘          │
│                          │                                  │
│                          ▼                                  │
│   ┌──────────────────────────────────────────────┐          │
│   │                 dep.ts                       │          │
│   │  targetMap: target → key → Dep               │          │
│   │  track(): 收集依赖                           │          │
│   │  trigger(): 触发更新                         │          │
│   └──────────────────────────────────────────────┘          │
│                          │                                  │
│                          ▼                                  │
│   ┌──────────────────────────────────────────────┐          │
│   │               system.ts (复用)               │          │
│   │  link(): 建立 Dep ↔ Sub 关系                 │          │
│   │  propagate(): 传播更新                        │          │
│   │  clearTracking(): 清理依赖                   │          │
│   └──────────────────────────────────────────────┘          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### 总结

这次改动实现了 `reactive` API，与之前的 `ref` 形成互补：

| API | 适用场景 | 特点 |
|-----|---------|------|
| `ref` | 基本类型、单一值 | `.value` 访问，自动深层响应式 |
| `reactive` | 对象、复杂结构 | 直接属性访问，自动深层响应式 |

同时复用了之前实现的链表依赖收集系统（`system.ts`），保持了架构的一致性。