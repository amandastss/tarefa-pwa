<template>
  <form class="task-form" @submit.prevent="handleSubmit">
    <div class="task-row">
      <input v-model="newTask" type="text" placeholder="Nova tarefa..." class="task-input" />
      <button type="submit" class="task-button" :disabled="uploading">
        {{ editingTask ? 'Alterar' : 'Adicionar' }}
      </button>
      <button v-if="editingTask" type="button" class="task-button-cancel" @click="handleCancel">
        Cancelar
      </button>
    </div>

    <div class="image-section">
      <img
        v-if="previewUrl || editingTask?.img_url"
        :src="previewUrl || editingTask?.img_url"
        class="image-preview"
        alt="Imagem da tarefa"
      />

      <div class="image-controls">
        <button
          v-if="!previewUrl && !showCameraCapture"
          type="button"
          class="task-button-secondary"
          @click="toggleCamera"
        >
          {{ cameraMode === 'environment' ? 'Usar selfie' : 'Usar traseira' }}
        </button>

        <label v-if="!showCameraCapture" class="image-label" :class="{ disabled: uploading }">
          <span v-if="uploading" class="upload-status">Enviando...</span>
          <span v-else>
            {{
              previewUrl || editingTask?.img_url
                ? 'Trocar imagem'
                : isMobileDevice
                  ? 'Fotografar'
                  : 'Adicionar imagem'
            }}
          </span>
          <input
            type="file"
            accept="image/jpeg,image/png"
            class="image-input"
            :capture="cameraMode"
            :disabled="uploading"
            @change="handleImageChange"
          />
        </label>

        <button
          type="button"
          class="task-button-secondary"
          @click="showCameraCapture = !showCameraCapture"
        >
          {{ showCameraCapture ? 'Fechar câmera' : 'Abrir preview ao vivo' }}
        </button>

        <p v-if="!hasCamera" class="camera-warning">
          Câmera não detectada. Você pode selecionar um arquivo manualmente.
        </p>
      </div>
    </div>

    <CameraCapture v-if="showCameraCapture" @captured="handleCameraCapture" />
  </form>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import tasksApi from '../api/tasksApi.js'
import CameraCapture from './CameraCapture.vue'

const props = defineProps({
  editingTask: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['add', 'update', 'cancel'])
const newTask = ref('')
const previewUrl = ref(null)
const imgAttachmentKey = ref(null)
const uploading = ref(false)
const cameraMode = ref('environment')
const hasCamera = ref(false)
const showCameraCapture = ref(false)
const location = ref(null)

const isMobileDevice = ref(!window.matchMedia('(pointer: fine)').matches)

watch(
  () => props.editingTask,
  (task) => {
    newTask.value = task ? task.title : ''
    if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
    previewUrl.value = null
    imgAttachmentKey.value = null
    location.value = null
  },
)

onMounted(async () => {
  hasCamera.value = await checkCameraSupport()
})

function toggleCamera() {
  cameraMode.value = cameraMode.value === 'environment' ? 'user' : 'environment'
}

async function checkCameraSupport() {
  if (!navigator.mediaDevices?.enumerateDevices) return false
  try {
    const devices = await navigator.mediaDevices.enumerateDevices()
    return devices.some((device) => device.kind === 'videoinput')
  } catch {
    return false
  }
}

function getCurrentLocation() {
  return new Promise((resolve) => {
    if (!navigator.geolocation) {
      resolve(null)
      return
    }
    navigator.geolocation.getCurrentPosition(
      (position) => {
        resolve({
          latitude: position.coords.latitude,
          longitude: position.coords.longitude,
        })
      },
      () => {
        resolve(null)
      },
      { enableHighAccuracy: true, timeout: 10000, maximumAge: 0 },
    )
  })
}

async function handleCameraCapture(file) {
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
  previewUrl.value = URL.createObjectURL(file)
  uploading.value = true
  location.value = await getCurrentLocation()

  try {
    const response = await tasksApi.uploadImage(file)
    imgAttachmentKey.value = response.data.attachment_key
  } catch (err) {
    console.error(err)
    previewUrl.value = null
    imgAttachmentKey.value = null
    location.value = null
  } finally {
    uploading.value = false
    showCameraCapture.value = false
  }
}

async function handleImageChange(event) {
  const file = event.target.files[0]
  if (!file) return

  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
  previewUrl.value = URL.createObjectURL(file)
  uploading.value = true
  location.value = await getCurrentLocation()

  try {
    const response = await tasksApi.uploadImage(file)
    imgAttachmentKey.value = response.data.attachment_key
  } catch (err) {
    console.error('Erro ao fazer upload da imagem', err)
    previewUrl.value = null
    imgAttachmentKey.value = null
    location.value = null
  } finally {
    uploading.value = false
  }
}

async function handleSubmit() {
  if (!newTask.value.trim()) return

  const payload = {
    title: newTask.value.trim(),
    imgAttachmentKey: imgAttachmentKey.value,
    location: location.value,
  }

  if (props.editingTask) {
    emit('update', props.editingTask.id, payload)
  } else {
    emit('add', payload)
  }

  newTask.value = ''
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
  previewUrl.value = null
  imgAttachmentKey.value = null
  location.value = null
}

function handleCancel() {
  newTask.value = ''
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
  previewUrl.value = null
  imgAttachmentKey.value = null
  location.value = null
  showCameraCapture.value = false
  emit('cancel')
}
</script>

<style scoped>
.task-form {
  margin-bottom: 24px;
}

.task-row {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

.task-input {
  flex: 1;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.2s;
}

.task-input:focus {
  border-color: #4a90d9;
}

.task-button {
  padding: 12px 20px;
  background-color: #4a90d9;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.task-button:hover:not(:disabled) {
  background-color: #357abd;
}

.task-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.task-button-cancel {
  padding: 12px 16px;
  background-color: transparent;
  color: #666;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: border-color 0.2s;
}

.task-button-cancel:hover {
  border-color: #aaa;
}

.image-section {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px;
  background: #f8f9fa;
  border-radius: 8px;
  border: 1px dashed #ccc;
  flex-wrap: wrap;
}

.image-preview {
  width: 56px;
  height: 56px;
  object-fit: cover;
  border-radius: 6px;
  border: 1px solid #ddd;
  flex-shrink: 0;
}

.image-controls {
  display: flex;
  flex-direction: column;
  gap: 10px;
  min-width: 220px;
}

.image-label {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  background: white;
  border: 1.5px solid #4a90d9;
  color: #4a90d9;
  border-radius: 6px;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.image-label:hover:not(.disabled) {
  background: #eaf2fb;
}

.image-label.disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.image-input {
  display: none;
}

.upload-status {
  color: #888;
}

.task-button-secondary {
  padding: 10px 14px;
  background: #f1f5f9;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  color: #334155;
  cursor: pointer;
}

.camera-warning {
  font-size: 0.75rem;
  color: #e67e22;
  margin: 0;
}
</style>
