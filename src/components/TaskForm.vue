<template>
  <form class="task-form" @submit.prevent="handleSubmit">
    <!-- Tarefa -->
    <div class="task-row">
      <input
        v-model="newTask"
        type="text"
        placeholder="Nova tarefa..."
        class="task-input"
      />

      <button
        type="submit"
        class="task-button"
        :disabled="uploading"
      >
        {{ editingTask ? 'Alterar' : 'Adicionar' }}
      </button>

      <button
        v-if="editingTask"
        type="button"
        class="task-button-cancel"
        @click="handleCancel"
      >
        Cancelar
      </button>
    </div>

    <!-- LOCALIZAÇÃO -->
    <div class="location-section">
      <div class="location-header">
        <strong>Localização</strong>

        <button
          type="button"
          class="location-button"
          :disabled="gettingLocation"
          @click="handleGetLocation"
        >
          {{ gettingLocation ? 'Obtendo localização...' : 'Obter localização' }}
        </button>
      </div>

      <p v-if="locationError" class="location-error">
        {{ locationError }}
      </p>

      <div v-if="location" class="location-info">
        <p v-if="location.label" class="location-label">
          {{ location.label }}
        </p>

        <p class="coordinates">
          Latitude: {{ location.latitude.toFixed(6) }}
          <br />
          Longitude: {{ location.longitude.toFixed(6) }}
        </p>

        <p
          v-if="location.accuracy"
          class="accuracy"
        >
          Precisão aproximada:
          {{ Math.round(location.accuracy) }} metros
        </p>

        <TaskLocationMap :location="location" />

        <button
          type="button"
          class="remove-location-button"
          @click="removeLocation"
        >
          Remover localização
        </button>
      </div>

      <p v-else class="location-empty">
        Nenhuma localização adicionada.
      </p>
    </div>

    <!-- IMAGEM -->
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

        <label
          v-if="!showCameraCapture"
          class="image-label"
          :class="{ disabled: uploading }"
        >
          <span v-if="uploading" class="upload-status">
            Enviando...
          </span>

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
          {{
            showCameraCapture
              ? 'Fechar câmera'
              : 'Abrir preview ao vivo'
          }}
        </button>

        <p v-if="!hasCamera" class="camera-warning">
          Câmera não detectada. Você pode selecionar um arquivo manualmente.
        </p>
      </div>
    </div>

    <CameraCapture
      v-if="showCameraCapture"
      @captured="handleCameraCapture"
    />
  </form>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import tasksApi from '../api/tasksApi.js'
import geocodingApi from '../api/geocodingApi.js'
import CameraCapture from './CameraCapture.vue'
import TaskLocationMap from './TaskLocationMap.vue'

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
const locationError = ref('')
const gettingLocation = ref(false)

const isMobileDevice = ref(
  !window.matchMedia('(pointer: fine)').matches,
)

watch(
  () => props.editingTask,
  async (task) => {
    newTask.value = task ? task.title : ''

    if (previewUrl.value) {
      URL.revokeObjectURL(previewUrl.value)
    }

    previewUrl.value = null
    imgAttachmentKey.value = null

    /*
     * Carrega a localização existente quando estiver editando.
     */
    if (task && task.latitude != null && task.longitude != null) {
      location.value = {
        latitude: task.latitude,
        longitude: task.longitude,
        accuracy: task.geolocation_accuracy ?? 0,
        timestamp: task.geolocation_timestamp ?? null,
        label: task.location_label ?? null,
      }
    } else if (task?.location) {
      /*
       * Compatibilidade caso o backend ainda devolva
       * a localização dentro de "location".
       */
      location.value = {
        latitude: task.location.latitude,
        longitude: task.location.longitude,
        accuracy: task.location.accuracy ?? 0,
        timestamp: task.location.timestamp ?? null,
        label: task.location.label ?? null,
      }
    } else {
      location.value = null
    }

    locationError.value = ''
  },
  { immediate: true },
)

onMounted(async () => {
  hasCamera.value = await checkCameraSupport()
})

function toggleCamera() {
  cameraMode.value =
    cameraMode.value === 'environment'
      ? 'user'
      : 'environment'
}

async function checkCameraSupport() {
  if (!navigator.mediaDevices?.enumerateDevices) {
    return false
  }

  try {
    const devices =
      await navigator.mediaDevices.enumerateDevices()

    return devices.some(
      (device) => device.kind === 'videoinput',
    )
  } catch {
    return false
  }
}

/*
 * Captura a localização atual do dispositivo.
 */
function requestCurrentLocation() {
  return new Promise((resolve) => {
    if (!navigator.geolocation) {
      locationError.value =
        'Seu navegador não suporta geolocalização.'

      resolve(null)
      return
    }

    navigator.geolocation.getCurrentPosition(
      (position) => {
        resolve({
          latitude: position.coords.latitude,
          longitude: position.coords.longitude,
          accuracy: position.coords.accuracy,
          timestamp: new Date(
            position.timestamp,
          ).toISOString(),
        })
      },

      (error) => {
        console.error(
          'Erro ao obter localização:',
          error,
        )

        if (error.code === 1) {
          locationError.value =
            'Permissão de localização negada. Autorize a localização no navegador.'
        } else if (error.code === 2) {
          locationError.value =
            'Não foi possível determinar sua localização.'
        } else if (error.code === 3) {
          locationError.value =
            'A localização demorou muito para responder.'
        } else {
          locationError.value =
            'Não foi possível obter sua localização.'
        }

        resolve(null)
      },

      {
        enableHighAccuracy: true,
        timeout: 10000,
        maximumAge: 0,
      },
    )
  })
}

/*
 * Botão "Obter localização".
 *
 * Primeiro captura o GPS.
 * Depois tenta descobrir o endereço.
 */
async function handleGetLocation() {
  locationError.value = ''
  gettingLocation.value = true

  const captured = await requestCurrentLocation()

  if (!captured) {
    gettingLocation.value = false
    return
  }

  /*
   * Primeiro salva as coordenadas.
   * Assim, se o geocoder falhar,
   * a localização continua disponível.
   */
  location.value = {
    latitude: captured.latitude,
    longitude: captured.longitude,
    accuracy: captured.accuracy,
    timestamp: captured.timestamp,
    label: null,
  }

  try {
    const address = await geocodingApi.reverse(
      captured.latitude,
      captured.longitude,
    )

    if (address?.label) {
      location.value = {
        ...location.value,
        label: address.label,
      }
    }
  } catch (error) {
    console.error(
      'Erro ao consultar endereço:',
      error,
    )

    locationError.value =
      'Localização obtida, mas não foi possível identificar a rua.'
  } finally {
    gettingLocation.value = false
  }
}

/*
 * Remove completamente a localização.
 */
function removeLocation() {
  location.value = null
  locationError.value = ''
}

/*
 * Captura de imagem pela câmera.
 */
async function handleCameraCapture(file) {
  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }

  previewUrl.value = URL.createObjectURL(file)
  uploading.value = true

  try {
    const response =
      await tasksApi.uploadImage(file)

    imgAttachmentKey.value =
      response.data.attachment_key
  } catch (err) {
    console.error(err)

    previewUrl.value = null
    imgAttachmentKey.value = null
  } finally {
    uploading.value = false
    showCameraCapture.value = false
  }
}

/*
 * Upload de imagem.
 */
async function handleImageChange(event) {
  const file = event.target.files[0]

  if (!file) return

  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }

  previewUrl.value = URL.createObjectURL(file)
  uploading.value = true

  try {
    const response =
      await tasksApi.uploadImage(file)

    imgAttachmentKey.value =
      response.data.attachment_key
  } catch (err) {
    console.error(
      'Erro ao fazer upload da imagem',
      err,
    )

    previewUrl.value = null
    imgAttachmentKey.value = null
  } finally {
    uploading.value = false
  }
}

/*
 * Salva a tarefa.
 */
async function handleSubmit() {
  if (!newTask.value.trim()) return

  const payload = {
    title: newTask.value.trim(),

    imgAttachmentKey:
      imgAttachmentKey.value,

    /*
     * Campos esperados pelo backend.
     */
    latitude:
      location.value?.latitude ?? null,

    longitude:
      location.value?.longitude ?? null,

    geolocation_accuracy:
      location.value?.accuracy ?? null,

    geolocation_timestamp:
      location.value?.timestamp ?? null,

    location_label:
      location.value?.label ?? null,
  }

  if (props.editingTask) {
    emit(
      'update',
      props.editingTask.id,
      payload,
    )
  } else {
    emit('add', payload)
  }

  newTask.value = ''

  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }

  previewUrl.value = null
  imgAttachmentKey.value = null
  location.value = null
}

/*
 * Cancela edição.
 */
function handleCancel() {
  newTask.value = ''

  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }

  previewUrl.value = null
  imgAttachmentKey.value = null
  location.value = null
  locationError.value = ''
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
}

.task-button-cancel:hover {
  border-color: #aaa;
}

/* =========================
   LOCALIZAÇÃO
   ========================= */

.location-section {
  margin-bottom: 12px;
  padding: 14px;
  background: #f8f9fa;
  border: 1px dashed #ccc;
  border-radius: 8px;
}

.location-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.location-button {
  padding: 9px 14px;
  background: #4a90d9;
  color: white;
  border: none;
  border-radius: 7px;
  cursor: pointer;
}

.location-button:hover:not(:disabled) {
  background: #357abd;
}

.location-button:disabled {
  opacity: 0.6;
  cursor: wait;
}

.location-empty {
  margin: 10px 0 0;
  font-size: 0.875rem;
  color: #777;
}

.location-error {
  margin: 10px 0;
  color: #c62828;
  font-size: 0.875rem;
}

.location-info {
  margin-top: 12px;
}

.location-label {
  margin: 0 0 8px;
  font-weight: 600;
  color: #333;
}

.coordinates {
  margin: 0 0 6px;
  font-size: 0.8rem;
  color: #666;
}

.accuracy {
  margin: 0 0 10px;
  font-size: 0.8rem;
  color: #666;
}

.remove-location-button {
  margin-top: 10px;
  padding: 8px 12px;
  background: transparent;
  color: #c62828;
  border: 1px solid #c62828;
  border-radius: 7px;
  cursor: pointer;
}

.remove-location-button:hover {
  background: #ffebee;
}

/* =========================
   IMAGEM
   ========================= */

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