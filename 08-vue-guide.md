# Vue 3 2025 Complete Developer Guide

## Table of Contents
1. [Vue 3 Fundamentals](#fundamentals)
2. [Options API vs Composition API](#apis)
3. [Composition API Deep Dive](#composition)
4. [Reactive State Management](#reactivity)
5. [Components & Props](#components)
6. [Vue Router](#router)
7. [Pinia State Management](#pinia)
8. [Testing Vue Apps](#testing)
9. [Performance & Best Practices](#performance)
10. [Interview Questions](#interview-questions)

---

## Vue 3 Fundamentals {#fundamentals}

### Vue 3 Architecture

**Vue.js** is a progressive JavaScript framework for building user interfaces with a gentle learning curve and rich ecosystem. Vue 3 introduces the Composition API for better code organization.

**Why Vue 3?**
- Progressive enhancement (can use as much or as little as needed)
- Approachable yet powerful
- Reactive data binding
- Component-based architecture
- Excellent tooling (Vite integration)
- Smaller bundle size
- Composition API for better reusability

### Project Setup

```bash
# Create new Vue 3 project with Vite
npm create vue@latest

# Or with TypeScript
npm create vue@latest -- --typescript
```

### Basic Vue Application

```typescript
// main.ts
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(router)
app.mount('#app')
```

```vue
<!-- App.vue -->
<template>
  <div>
    <header>
      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav>
    </header>
    
    <main>
      <RouterView />
    </main>
  </div>
</template>

<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<style>
* {
  margin: 0;
  padding: 0;
}
</style>
```

---

## Options API vs Composition API {#apis}

### Options API (Vue 2 Style)

```vue
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
    <p>Doubled: {{ doubled }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0
    }
  },
  computed: {
    doubled() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  watch: {
    count(newValue) {
      console.log('Count changed to:', newValue)
    }
  },
  mounted() {
    console.log('Component mounted')
  },
  unmounted() {
    console.log('Component unmounted')
  }
}
</script>
```

### Composition API (Vue 3, Recommended)

```vue
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
    <p>Doubled: {{ doubled }}</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const count = ref(0)

const doubled = computed(() => count.value * 2)

const increment = () => {
  count.value++
}

watch(count, (newValue) => {
  console.log('Count changed to:', newValue)
})

onMounted(() => {
  console.log('Component mounted')
})

onUnmounted(() => {
  console.log('Component unmounted')
})
</script>
```

**Comparison:**

| Feature | Options API | Composition API |
|---------|------------|-----------------|
| Learning curve | Lower for beginners | Steeper but powerful |
| Code organization | By option type | By feature |
| Reusability | Mixins (limited) | Composables (flexible) |
| TypeScript | Partial | Excellent |
| Performance | Good | Better (more granular) |
| Best for | Small apps | Large/complex apps |

---

## Composition API Deep Dive {#composition}

### ref() for Primitive Values

```typescript
import { ref } from 'vue'

// ref wraps primitive values to make them reactive
const count = ref(0)
const name = ref('John')
const isVisible = ref(false)

// Access value with .value
console.log(count.value) // 0
count.value++ // Increment

// In template, .value is auto-unwrapped
template: '{{ count }}' // No .value needed
```

### reactive() for Objects

```typescript
import { reactive } from 'vue'

// reactive for objects/arrays
const user = reactive({
  name: 'John',
  age: 30,
  email: 'john@example.com'
})

// Direct property access (no .value needed)
user.name = 'Jane'
user.age++

// Good for complex objects with many properties
const form = reactive({
  username: '',
  email: '',
  password: '',
  rememberMe: false
})
```

### When to use ref() vs reactive()

```typescript
// Use ref() for primitives and when you need reassignment
const counter = ref(0)
counter.value = 10 // Can reassign entire value

// Use reactive() for objects where you modify properties
const user = reactive({ name: 'John' })
user.name = 'Jane' // Modify properties

// Best practice: use ref() for most cases
const formData = ref({
  username: '',
  email: ''
})

// Mixing refs in reactive (auto-unwrapped)
const state = reactive({
  count: ref(0),
  name: 'John'
})
// state.count is auto-unwrapped in reactive
state.count++ // Works without .value
```

### computed() for Derived State

```typescript
import { computed, ref } from 'vue'

const firstName = ref('John')
const lastName = ref('Doe')

// Computed property auto-updates when dependencies change
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})

// Computed with setter
const displayName = computed({
  get() {
    return `${firstName.value} ${lastName.value}`
  },
  set(newValue) {
    [firstName.value, lastName.value] = newValue.split(' ')
  }
})
```

### watch() for Side Effects

```typescript
import { watch, ref } from 'vue'

const count = ref(0)
const user = ref({ name: 'John' })

// Watch single ref
watch(count, (newValue, oldValue) => {
  console.log(`Count changed from ${oldValue} to ${newValue}`)
})

// Watch reactive property
watch(() => user.value.name, (newName) => {
  console.log('Name changed to:', newName)
})

// Watch multiple sources
watch([count, () => user.value.name], ([newCount, newName]) => {
  console.log(`Count: ${newCount}, Name: ${newName}`)
})

// Immediate and deep watching
watch(user, (newUser) => {
  console.log('User changed:', newUser)
}, { deep: true, immediate: true })

// Stop watching
const stopWatch = watch(count, () => {
  // ...
})
stopWatch() // Stop watching
```

### watchEffect() for Automatic Dependencies

```typescript
import { watchEffect, ref } from 'vue'

const count = ref(0)
const multiplier = ref(2)

// watchEffect tracks dependencies automatically
watchEffect(() => {
  console.log(`Result: ${count.value * multiplier.value}`)
})

// Cleaner than watch for multiple dependencies
watchEffect(() => {
  if (count.value > 10) {
    console.log('Count is high!')
  }
})
```

---

## Reactive State Management {#reactivity}

### Basic Reactivity

```vue
<template>
  <div>
    <input v-model="message" />
    <p>{{ message }}</p>
    
    <p>{{ reversed }}</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const message = ref('')

const reversed = computed(() => {
  return message.value.split('').reverse().join('')
})
</script>
```

### Complex State with Composition

```typescript
// useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  
  const doubled = computed(() => count.value * 2)
  const tripled = computed(() => count.value * 3)
  
  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = initialValue
  
  return { count, doubled, tripled, increment, decrement, reset }
}
```

```vue
<script setup>
import { useCounter } from './composables/useCounter'

const { count, doubled, increment, decrement, reset } = useCounter(10)
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <p>Doubled: {{ doubled }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

---

## Components & Props {#components}

### Props and Emits

```vue
<!-- ParentComponent.vue -->
<template>
  <ChildComponent 
    :title="'Hello Child'"
    :count="10"
    @increment="handleIncrement"
  />
</template>

<script setup>
const handleIncrement = (newValue) => {
  console.log('Child incremented to:', newValue)
}
</script>
```

```vue
<!-- ChildComponent.vue -->
<template>
  <div>
    <h2>{{ title }}</h2>
    <p>Count: {{ count }}</p>
    <button @click="emit('increment', count + 1)">Increment</button>
  </div>
</template>

<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'

const props = defineProps<{
  title: string
  count: number
}>()

const emit = defineEmits<{
  increment: [newValue: number]
}>()

// With defaults
const propsWithDefaults = withDefaults(
  defineProps<{ message?: string }>(),
  { message: 'Hello' }
)
</script>
```

### Slots for Content Projection

```vue
<!-- CardComponent.vue -->
<template>
  <div class="card">
    <header class="card-header">
      <slot name="header">Default Header</slot>
    </header>
    
    <div class="card-body">
      <slot>Default content</slot>
    </div>
    
    <footer class="card-footer">
      <slot name="footer">Default Footer</slot>
    </footer>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ccc;
  border-radius: 4px;
}
</style>
```

```vue
<!-- Usage -->
<template>
  <Card>
    <template #header>
      <h1>Card Title</h1>
    </template>
    
    <p>Main content goes here</p>
    
    <template #footer>
      <button>Close</button>
    </template>
  </Card>
</template>
```

---

## Vue Router {#router}

### Router Setup

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const routes = [
  {
    path: '/',
    name: 'Home',
    component: HomeView
  },
  {
    path: '/about',
    name: 'About',
    component: () => import('../views/AboutView.vue') // Lazy load
  },
  {
    path: '/user/:id',
    component: () => import('../views/UserView.vue'),
    children: [
      {
        path: 'settings',
        component: () => import('../views/UserSettings.vue')
      }
    ]
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'NotFound',
    component: () => import('../views/NotFoundView.vue')
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
```

### Navigation and Route Guards

```typescript
// router/guards.ts
import { useAuthStore } from '../stores/auth'

export const setupRouterGuards = (router) => {
  router.beforeEach((to, from, next) => {
    const authStore = useAuthStore()
    
    if (to.meta.requiresAuth && !authStore.isLoggedIn) {
      next('/login')
    } else {
      next()
    }
  })
}

// Define meta in routes
const routes = [
  {
    path: '/dashboard',
    component: DashboardView,
    meta: { requiresAuth: true }
  }
]
```

### Programmatic Navigation

```vue
<script setup lang="ts">
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

const goToHome = () => {
  router.push('/')
  // or router.push({ name: 'Home' })
}

const goToUser = (id: number) => {
  router.push({ name: 'User', params: { id } })
  // or router.push(`/user/${id}`)
}

const goBack = () => {
  router.back()
}

// Access route params
const userId = route.params.id
const searchQuery = route.query.q
</script>
```

---

## Pinia State Management {#pinia}

### Pinia Store (Options Style)

```typescript
// stores/counter.ts
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
    name: 'Counter'
  }),
  
  getters: {
    doubled: (state) => state.count * 2,
    tripled: (state) => state.count * 3,
    
    // Computed getter
    fullInfo: (state) => `${state.name}: ${state.count}`
  },
  
  actions: {
    increment() {
      this.count++
    },
    
    decrement() {
      this.count--
    },
    
    setCount(newCount: number) {
      this.count = newCount
    },
    
    // Async action
    async fetchCount() {
      const data = await fetch('/api/count').then(r => r.json())
      this.count = data.count
    }
  }
})
```

### Pinia Store (Composition Style)

```typescript
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // State (refs become state)
  const user = ref(null)
  const loading = ref(false)
  const error = ref(null)
  
  // Getters (computed become getters)
  const isLoggedIn = computed(() => user.value !== null)
  const userEmail = computed(() => user.value?.email || '')
  
  // Actions (functions become actions)
  const login = async (email: string, password: string) => {
    loading.value = true
    try {
      const response = await fetch('/api/login', {
        method: 'POST',
        body: JSON.stringify({ email, password })
      })
      user.value = await response.json()
    } catch (err) {
      error.value = err.message
    } finally {
      loading.value = false
    }
  }
  
  const logout = () => {
    user.value = null
  }
  
  // Must return everything to expose to components
  return { user, loading, error, isLoggedIn, userEmail, login, logout }
})
```

### Using Pinia in Components

```vue
<template>
  <div>
    <p>Count: {{ counterStore.count }}</p>
    <p>Doubled: {{ counterStore.doubled }}</p>
    
    <button @click="counterStore.increment">+</button>
    <button @click="counterStore.decrement">-</button>
    
    <!-- Destructure with storeToRefs for reactivity -->
    <p>Count (destructured): {{ count }}</p>
  </div>
</template>

<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from '../stores/counter'

const counterStore = useCounterStore()

// Use storeToRefs for destructuring state while maintaining reactivity
const { count, doubled } = storeToRefs(counterStore)
const { increment, decrement } = counterStore
</script>
```

---

## Testing Vue Apps {#testing}

### Unit Testing with Vitest

```typescript
// __tests__/useCounter.spec.ts
import { describe, it, expect } from 'vitest'
import { useCounter } from '../composables/useCounter'

describe('useCounter', () => {
  it('increments count', () => {
    const { count, increment } = useCounter()
    expect(count.value).toBe(0)
    
    increment()
    expect(count.value).toBe(1)
  })
  
  it('decrements count', () => {
    const { count, decrement } = useCounter()
    decrement()
    expect(count.value).toBe(-1)
  })
})
```

### Component Testing

```typescript
// __tests__/Counter.spec.ts
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import Counter from '../components/Counter.vue'

describe('Counter Component', () => {
  it('renders count', () => {
    const wrapper = mount(Counter)
    expect(wrapper.text()).toContain('Count: 0')
  })
  
  it('increments on button click', async () => {
    const wrapper = mount(Counter)
    const button = wrapper.find('button')
    
    await button.trigger('click')
    expect(wrapper.text()).toContain('Count: 1')
  })
})
```

---

## Performance & Best Practices {#performance}

### Code Splitting & Lazy Loading

```typescript
// Lazy load routes
const routes = [
  {
    path: '/dashboard',
    component: () => import('../views/Dashboard.vue')
  },
  {
    path: '/admin',
    component: () => import(/* webpackChunkName: "admin" */ '../views/Admin.vue')
  }
]

// Dynamic imports for components
const HeavyComponent = defineAsyncComponent(() =>
  import('../components/HeavyComponent.vue')
)
```

### Optimize Reactivity

```vue
<script setup>
import { ref, reactive, computed, watch } from 'vue'

// ✅ Good: use computed for derived values
const fullName = computed(() => `${firstName.value} ${lastName.value}`)

// ❌ Bad: manually update in watchers
// const fullName = ref('')
// watch([firstName, lastName], () => {
//   fullName.value = `${firstName.value} ${lastName.value}`
// })

// ✅ Good: use watchEffect for side effects
watchEffect(() => {
  if (count.value > 10) {
    console.log('Count is high!')
  }
})

// ✅ Good: use storeToRefs to maintain reactivity
const { count, doubled } = storeToRefs(counterStore)
</script>
```

### List Rendering Performance

```vue
<template>
  <!-- Always use :key with unique identifier -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
  
  <!-- ✅ Good: use v-show for frequently toggled elements -->
  <div v-show="isVisible">Content</div>
  
  <!-- ❌ Bad: use v-if for rarely toggled elements -->
  <!-- <div v-if="isVisible">Content</div> -->
</template>
```

---

## Interview Questions {#interview-questions}

**Q: What's the difference between ref() and reactive()?**

A: ref() wraps primitive values and objects, accessed via .value. reactive() is for objects only, with direct property access. Use ref() for primitives and when reassignment is needed. Use reactive() for complex objects where you modify properties.

**Q: Explain the Composition API advantages over Options API.**

A: Composition API groups related logic together in composables, better reusability. Excellent TypeScript support. Smaller bundle when using tree-shaking. Options API is simpler for beginners but less flexible for large components.

**Q: How does Pinia improve on Vuex?**

A: Pinia has simpler API (no mutations), better TypeScript support, automatic state splitting, and smaller bundle. No boilerplate needed. Better DevTools integration. Recommended for new projects.

**Q: What's lazy loading in Vue Router?**

A: Lazy loading splits route components into separate chunks, loaded only when needed. Use dynamic imports: `component: () => import('./View.vue')`. Improves initial load time.

**Q: How do you handle async operations in Vue?**

A: Use async/await in actions or composables. Return promises and handle in template with Suspense or loading states. Use FutureBuilder pattern or StreamBuilder alternatives for streaming data.

---

## Best Practices Checklist

- [ ] Use Composition API with `<script setup>`
- [ ] Prefer ref() over reactive()
- [ ] Use computed() for derived values
- [ ] Use watchEffect() for side effects
- [ ] Lazy load routes and components
- [ ] Use Pinia for state management
- [ ] Always use :key in v-for
- [ ] Use storeToRefs for store destructuring
- [ ] Implement proper error handling
- [ ] Test components and composables
- [ ] Use v-show for frequent toggles
- [ ] Optimize list rendering with keys