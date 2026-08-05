<template>
  <OfflineBanner />
  <AppHeader :unread-notifications="unreadNotifications" @clear-unread="clearUnread" />
  <main>
    <router-view />
  </main>
  <NotificationPrompt />
</template>

<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import OfflineBanner from './components/OfflineBanner.vue'
import NotificationPrompt from './components/NotificationPrompt.vue'
import { useTasksStore } from './stores/tasks'
import { useAuthStore } from './stores/auth'

const tasksStore = useTasksStore()
const authStore = useAuthStore()
const unreadNotifications = ref(0)

function clearUnread() {
  unreadNotifications.value = 0
}

// Re-fetch automático quando o usuário clica em uma notificação e foca o app
function onSwMessage(event) {
  if (event.data?.type === 'PUSH_NOTIFICATION_CLICKED') {
    tasksStore.fetchTasks()
    unreadNotifications.value += 1
  }
}

onMounted(async () => {
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.addEventListener('message', onSwMessage)
  }

  // Se autenticado + permissão granted + sem endpoint local → re-subscribe silenciosamente
  if (
    authStore.isAuthenticated &&
    'serviceWorker' in navigator &&
    'Notification' in window &&
    Notification.permission === 'granted' &&
    !localStorage.getItem('push_endpoint')
  ) {
    navigator.serviceWorker.ready.then((reg) => authStore.subscribe(reg)).catch(() => {})
  }
})

onUnmounted(() => {
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.removeEventListener('message', onSwMessage)
  }
})
</script>
<style scoped>
main {
  padding-bottom: 40px;
}
</style>
