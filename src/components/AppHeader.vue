<template>
  <header class="app-header">
    <h1>Meus gestor de Tarefas!!!!</h1>
    <nav>
      <router-link to="/">Início</router-link>
      <router-link to="/about">Sobre</router-link>
      <span v-if="authStore.userEmail" class="user-email">
        {{ authStore.userEmail }}
      </span>
      <button
        v-if="unreadNotifications > 0"
        class="notification-badge"
        type="button"
        @click="handleClearUnread"
      >
        {{ unreadNotifications }}
      </button>
      <button v-if="authStore.isAuthenticated" class="logout-btn" @click="handleLogout">
        Sair
      </button>
    </nav>
  </header>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const props = defineProps({
  unreadNotifications: {
    type: Number,
    default: 0,
  },
})
const emit = defineEmits(['clear-unread'])

const router = useRouter()
const authStore = useAuthStore()

function handleLogout() {
  authStore.logout()
  router.push('/login')
}

function handleClearUnread() {
  emit('clear-unread')
}
</script>

<style scoped>
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 2px solid #4a90d9;
  margin-bottom: 24px;
}

.app-header h1 {
  font-size: 1.4rem;
  color: #4a90d9;
}

nav {
  display: flex;
  gap: 16px;
}

nav a {
  text-decoration: none;
  color: #666;
  font-weight: 500;
  font-size: 0.9rem;
}

nav a.router-link-active {
  color: #4a90d9;
}

.user-email {
  color: #333;
  font-size: 0.9rem;
  align-self: center;
}

.notification-badge {
  background: #e53e3e;
  color: #fff;
  border: none;
  border-radius: 999px;
  padding: 0 0.6rem;
  min-width: 1.8rem;
  height: 1.8rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75rem;
  cursor: pointer;
}
</style>
