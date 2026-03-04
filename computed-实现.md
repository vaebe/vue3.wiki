# 新增文件：`computed.ts`

## ComputedRefImpl 类结构

```typescript
export class ComputedRefImpl<T = any> implements Sub, Dependency {
  // 作为 Dependency（被订阅者）
  subs: Link           // 订阅者链表头节点
  subsTail: Link       // 订阅者链表尾节点

  // 作为 Sub（订阅者）
  deps: Link           // 依赖项链表头节点
  depsTail: Link       // 依赖项链表尾节点

  tracking: boolean    // 追踪状态
  dirty: boolean = true  // 脏检查标记 ⭐ 关键属性

  _value: T            // 缓存值
}
```

**关键设计**：`computed` 既是 `Sub`（订阅依赖），又是 `Dependency`（被其他 effect 订阅）

```
         ┌─────────────────────────────────┐
         │       ComputedRefImpl           │
         │                                 │
ref ────→│  作为 Sub: deps → Link → ...    │
         │                                 │
         │  作为 Dependency: subs → Link → effect
         │                                 │
         └─────────────────────────────────┘
```

## 核心方法

**1. `get value()` - 惰性求值**

```typescript
get value() {
  // 脏了才重新计算
  if (this.dirty) {
    this.update()
  }

  // 建立订阅关系：让依赖这个 computed 的 effect 订阅它
  if (activeSub) {
    link(this, activeSub)
  }

  return this._value
}
```

**2. `update()` - 执行计算**

```typescript
update() {
  const prevSub = activeSub
  setActiveSub(this)      // 设置当前活跃订阅者为 computed 自身

  startTrack(this)        // 开始追踪

  try {
    const oldValue = this._value
    this._value = this.fn()
    return hasChanged(this._value, oldValue)  // 返回是否变化
  } finally {
    endTrack(this)        // 结束追踪，设置 dirty = false
    setActiveSub(prevSub) // 恢复之前的 effect
  }
}
```

---

# 修改文件：`system.ts`

## 1. 接口导出

```typescript
// 从 private 改为 public
export interface Dependency {
  subs: Link | undefined
  subsTail: Link | undefined
}

export interface Sub {
  deps: Link | undefined
  depsTail: Link | undefined
  tracking: boolean  // 新增：追踪状态
}
```

## 2. `propagate()` - 传播更新逻辑增强

```typescript
export function propagate(subs: Link) {
  let link = subs
  let queuedEffect: ReactiveEffect[] = []

  while (link) {
    const sub = link.sub as ReactiveEffect | ComputedRefImpl
    
    // 关键：检查 dirty 状态
    if (!sub.tracking && !sub.dirty) {
      sub.dirty = true  // 标记为脏

      if ('update' in sub) {
        // computed: 延迟计算，等真正访问 .value 时才计算
        processComputedUpdate(sub)
      } else {
        // effect: 加入执行队列
        queuedEffect.push(sub)
      }
    }
    link = link.nextSub
  }

  queuedEffect.forEach(effect => effect.notify())
}
```

## 3. `processComputedUpdate()` - computed 更新处理

```typescript
function processComputedUpdate(sub) {
  // 如果有订阅者，且值发生变化，才传播更新
  if (sub.subs && sub.update()) {
    propagate(sub.subs)  // 级联通知依赖这个 computed 的 effect
  }
}
```

## 4. `endTrack()` - 重置 dirty

```typescript
export function endTrack(sub: ReactiveEffect | ComputedRefImpl) {
  sub.tracking = false
  sub.dirty = false  // 新增：更新完成，标记为干净
  // ... 清理逻辑
}
```

---

# 修改文件：`effect.ts`

```typescript
export class ReactiveEffect implements Sub {
  tracking: boolean
  dirty: boolean = true  // 新增：脏检查标记
}

// 新增：设置当前活跃订阅者
export function setActiveSub(sub) {
  activeSub = sub
}
```

---

## 脏检查机制详解

`dirty` 是 computed 性能优化的核心：

```
┌─────────────────────────────────────────────────────────────┐
│                    computed 脏检查流程                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  初始状态: dirty = true                                      │
│                                                             │
│  ① 首次访问 c.value                                          │
│     dirty = true → 执行 update() → dirty = false            │
│     返回缓存的 _value                                        │
│                                                             │
│  ② 再次访问 c.value（依赖未变）                               │
│     dirty = false → 直接返回缓存的 _value ⚡ 不重新计算       │
│                                                             │
│  ③ 依赖变化，propagate 触发                                  │
│     dirty = true → 标记为脏（但不立即计算）                   │
│                                                             │
│  ④ 下次访问 c.value                                          │
│     dirty = true → 执行 update() → dirty = false            │
│     返回新的 _value                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 完整的依赖链

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   ref ──→ computed ──→ effect                               │
│    │         │          │                                   │
│    │         │          │                                   │
│    ▼         ▼          ▼                                   │
│  Dep.subs  作为Sub     执行 fn()                             │
│    │      作为Dep      打印 c.value                          │
│    │         │          │                                   │
│    │         │          │                                   │
│    ▼         ▼          │                                   │
│   Link ←─── Link ←─────┘                                    │
│                                                             │
│   当 ref 变化时:                                             │
│   1. trigger ref → propagate(ref.subs)                      │
│   2. computed.dirty = true                                  │
│   3. computed.update() 检查值是否变化                        │
│   4. 如果变化 → propagate(computed.subs)                    │
│   5. effect.notify() → 重新执行                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## demo-06.html 测试场景

```javascript
const age = ref(0)

const c = computed(() => {
  console.log(age.value)  // 只有 dirty=true 时才执行
  return age.value + 1
})

// 四次访问，只打印一次 age.value（惰性求值 + 缓存）
console.log(c.value)  // 执行计算，dirty: true → false
console.log(c.value)  // 直接返回缓存，不执行
console.log(c.value)  // 直接返回缓存，不执行
console.log(c.value)  // 直接返回缓存，不执行

effect(() => {
  // 即使调用两次 c.value，computed 也只计算一次
  console.log(c.value)  // 触发计算
  console.log(c.value)  // 使用缓存
})
```

---

# 总结

| 特性 | 实现方式 |
|------|---------|
| **惰性求值** | 只在访问 `.value` 时才计算 |
| **缓存** | `dirty = false` 时返回缓存值 |
| **懒计算** | 依赖变化只标记 dirty，真正访问时才计算 |
| **双向身份** | 既是 Sub（订阅依赖），又是 Dependency（被订阅） |
| **级联更新** | computed 值变化时才 propagate 给下游 effect |