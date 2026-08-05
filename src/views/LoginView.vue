<template>
  <div class="login-page">
    <div class="login-card">
      <div class="login-header">
        <div class="logo-badge">TASK</div>
        <div>
          <h1>Bem-vindo de volta</h1>
          <p>Faça login para acessar suas tarefas e notificações.</p>
        </div>
      </div>

      <div v-if="registered" class="alert success-alert">
        Conta criada com sucesso! Faça login para continuar.
      </div>
      <div v-if="errorMessage" class="alert error-alert">{{ errorMessage }}</div>

      <form class="login-form" @submit.prevent="handleLogin">
        <div class="field">
          <label for="email">Email</label>
          <input
            id="email"
            v-model="email"
            type="email"
            placeholder="seu@email.com"
            required
            autocomplete="email"
          />
        </div>

        <div class="field">
          <label for="password">Senha</label>
          <input
            id="password"
            v-model="password"
            type="password"
            placeholder="••••••••"
            required
            autocomplete="current-password"
          />
        </div>

        <button type="submit" class="submit-button" :disabled="loading">
          {{ loading ? 'Entrando...' : 'Entrar' }}
        </button>
      </form>

      <p class="register-link">
        Ainda não tem conta?
        <RouterLink to="/register">Criar uma agora</RouterLink>
      </p>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { useRouter, useRoute, RouterLink } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const router = useRouter()
const route = useRoute()
const authStore = useAuthStore()

const email = ref('')
const password = ref('')
const loading = ref(false)
const errorMessage = ref('')
const registered = computed(() => route.query.registered === 'true')

onMounted(() => {
  const msg = sessionStorage.getItem('auth_message')
  if (msg) {
    errorMessage.value = msg
    sessionStorage.removeItem('auth_message')
  }
})

async function handleLogin() {
  loading.value = true
  errorMessage.value = ''
  try {
    await authStore.login(email.value, password.value)
    router.push('/')
  } catch (err) {
    errorMessage.value = err.response?.data?.detail ?? 'Erro ao entrar. Verifique suas credenciais.'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.login-page {
  min-height: calc(100vh - 80px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px 16px;
  background: #f3f6f9;
}

.login-card {
  width: min(420px, 100%);
  background: #ffffff;
  border: 1px solid rgba(32, 47, 78, 0.08);
  border-radius: 24px;
  padding: 32px 28px;
}

.login-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 24px;
}

.logo-badge {
  width: 46px;
  height: 46px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #4a90d9;
  color: white;
  font-weight: 800;
  letter-spacing: 0.12em;
}

.login-header h1 {
  margin: 0 0 6px;
  font-size: 1.75rem;
  line-height: 1.1;
  color: #1f3a6b;
}

.login-header p {
  margin: 0;
  color: #616f86;
  font-size: 0.95rem;
}

.alert {
  border-radius: 14px;
  padding: 14px 16px;
  margin-bottom: 18px;
  font-size: 0.95rem;
}

.success-alert {
  background: #edf7f1;
  border: 1px solid #a6e0b4;
  color: #276942;
}

.error-alert {
  background: #fdf1f1;
  border: 1px solid #f0b7b7;
  color: #8b2626;
}

.login-form {
  display: grid;
  gap: 18px;
}

.field {
  display: grid;
  gap: 8px;
}

label {
  font-size: 0.9rem;
  color: #52607a;
  font-weight: 600;
}

input {
  width: 100%;
  min-height: 48px;
  padding: 0 14px;
  border-radius: 14px;
  border: 1px solid #dfe4ec;
  background: #f8fbff;
  color: #2c3e5d;
  font-size: 0.96rem;
  outline: none;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

input:focus {
  border-color: #4a90d9;
  box-shadow: 0 0 0 4px rgba(74, 144, 217, 0.12);
}

.submit-button {
  width: 100%;
  min-height: 52px;
  border: none;
  border-radius: 14px;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.02em;
  color: white;
  background: #4a90d9;
  cursor: pointer;
  transition:
    transform 0.15s ease,
    box-shadow 0.15s ease;
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: 0 10px 20px rgba(74, 144, 217, 0.18);
}

.submit-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.register-link {
  margin-top: 20px;
  text-align: center;
  color: #5d6b88;
  font-size: 0.95rem;
}

.register-link a {
  color: #4a90d9;
  font-weight: 700;
  text-decoration: none;
}

.register-link a:hover {
  text-decoration: underline;
}
</style>
