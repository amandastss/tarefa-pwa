<template>
  <div class="auth-page">
    <div class="auth-card">
      <div class="auth-header">
        <div class="logo-badge">TASK</div>
        <div>
          <h1>Criar conta</h1>
          <p>Cadastre-se para começar a gerenciar suas tarefas.</p>
        </div>
      </div>

      <div v-if="errorMessage" class="alert error-alert">{{ errorMessage }}</div>

      <form class="auth-form" @submit.prevent="handleRegister">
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
            autocomplete="new-password"
          />
        </div>

        <div class="field">
          <label for="confirmPassword">Confirmação de senha</label>
          <input
            id="confirmPassword"
            v-model="confirmPassword"
            type="password"
            placeholder="••••••••"
            required
            autocomplete="new-password"
          />
        </div>

        <button type="submit" class="submit-button" :disabled="loading">
          {{ loading ? 'Cadastrando...' : 'Cadastrar' }}
        </button>
      </form>

      <p class="register-link">
        Já tem conta?
        <RouterLink to="/login">Entrar agora</RouterLink>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, RouterLink } from 'vue-router'
import authApi from '@/api/authApi'

const router = useRouter()
const email = ref('')
const password = ref('')
const confirmPassword = ref('')
const loading = ref(false)
const errorMessage = ref('')

async function handleRegister() {
  if (password.value !== confirmPassword.value) {
    errorMessage.value = 'As senhas não coincidem.'
    return
  }

  loading.value = true
  errorMessage.value = ''

  try {
    await authApi.register(email.value, password.value)
    router.push({ path: '/login', query: { registered: 'true' } })
  } catch (err) {
    errorMessage.value = err.response?.data?.detail ?? 'Erro ao cadastrar. Tente novamente.'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.auth-page {
  min-height: calc(100vh - 80px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px 16px;
  background: #f3f6f9;
}

.auth-card {
  width: min(420px, 100%);
  background: #ffffff;
  border: 1px solid rgba(32, 47, 78, 0.08);
  border-radius: 24px;
  padding: 32px 28px;
}

.auth-header {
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

.auth-header h1 {
  margin: 0 0 6px;
  font-size: 1.75rem;
  line-height: 1.1;
  color: #1f3a6b;
}

.auth-header p {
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

.error-alert {
  background: #fdf1f1;
  border: 1px solid #f0b7b7;
  color: #8b2626;
}

.auth-form {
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
