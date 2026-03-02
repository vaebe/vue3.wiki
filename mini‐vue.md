# 避免无限递归

1. 在 `ReactiveEffect` 类中添加了 `tracking: boolean` 属性
2. 在 `propagate` 函数中添加了 `tracking` 状态检查，只收集不处于追踪状态的 effect
3. 在 `startTrack` 函数中设置 `tracking = true`
4. 在 `endTrack` 函数中设置 `tracking = false`

这次改动引入了 **追踪状态标记**，解决了一个潜在的问题：避免在依赖收集过程中触发 effect 重复执行。

---

### 改动 1：添加追踪状态属性

```typescript
// effect.ts
export class ReactiveEffect {
  deps: Link | undefined
  depsTail: Link | undefined
  
  tracking: boolean  // 新增：追踪状态标记
}
```

---

### 改动 2：追踪状态管理

```typescript
// system.ts

export function startTrack(sub: ReactiveEffect) {
  sub.tracking = true   // 开始追踪
  sub.depsTail = undefined
}

export function endTrack(sub: ReactiveEffect) {
  sub.tracking = false  // 结束追踪
  
  // 清理逻辑...
}
```

---

### 改动 3：propagate 中检查状态

```typescript
export function propagate(subs: Link) {
  let link = subs
  let queuedEffect: ReactiveEffect[] = []

  while (link) {
    const sub = link.sub as ReactiveEffect
    // 新增：不处于追踪状态时才收集执行
    if (!sub.tracking) {
      queuedEffect.push(sub)
    }
    link = link.nextSub
  }

  queuedEffect.forEach(effect => effect.notify())
}
```

---

### 为什么需要这个改动？

**问题场景**：

```javascript
const flag = ref(true)
const name = ref('zhangsan')

effect(() => {
  if (flag.value) {
    // 在追踪过程中，访问 name.value 会触发依赖收集
    // 但如果此时 name 被其他 effect 修改，会触发 propagate
    app.innerHTML = name.value
  }
})

// 假设有个 computed 或其他 effect 在追踪期间修改了 name
// 如果没有 tracking 标记，可能导致 effect 被重复触发
```

**无 tracking 标记时的问题**：

```
effect.run() 开始
  ↓
startTrack()
  ↓
执行 fn() 过程中访问 ref
  ↓
触发 ref 的 get → link() 收集依赖
  ↓
（假设此时有其他地方修改了同一个 ref）
  ↓
触发 ref 的 set → propagate() → effect.notify()
  ↓
effect 被加入队列准备再次执行！
  ↓
但当前 effect 还在执行中！
```

**有 tracking 标记后**：

```
effect.run() 开始
  ↓
startTrack() → tracking = true
  ↓
执行 fn() 过程中...
  ↓
如果此时 propagate 被触发
  ↓
检查 tracking === true → 跳过，不加入队列
  ↓
endTrack() → tracking = false
  ↓
effect 执行完成，状态正常
```

---

### 流程图示

```
┌─────────────────────────────────────────────────────────────┐
│                    effect 执行生命周期                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  run()                                                      │
│    │                                                        │
│    ▼                                                        │
│  startTrack() ──→ tracking = true                           │
│    │                                                        │
│    ▼                                                        │
│  执行 fn()                                                   │
│    │                                                        │
│    │  ┌────────────────────────────────────────┐            │
│    │  │ 此时如果 propagate 被触发:              │            │
│    │  │   if (!sub.tracking) → false, 跳过     │            │
│    │  │   effect 不会被加入执行队列             │            │
│    │  └────────────────────────────────────────┘            │
│    │                                                        │
│    ▼                                                        │
│  endTrack() ──→ tracking = false                            │
│    │                                                        │
│    ▼                                                        │
│  返回结果                                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### 总结

| 改动 | 作用 |
|------|------|
| `tracking` 属性 | 标记 effect 是否正在收集依赖 |
| `startTrack` 设置 `true` | 标记开始追踪，防止重复触发 |
| `endTrack` 设置 `false` | 标记追踪结束，恢复可触发状态 |
| `propagate` 检查状态 | 跳过正在追踪的 effect，避免重复执行 |