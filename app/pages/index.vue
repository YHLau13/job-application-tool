<template>
  <div class="page-content">
    <div class="form-container">
      <!-- First Row: PDF Upload Button -->
      <div class="row">
        <label class="row-label">Upload Your Resume (PDF)</label>
        <div class="upload-wrapper">
          <input
            ref="fileInput"
            type="file"
            accept=".pdf"
            @change="handleFileUpload"
            class="file-input"
            id="pdf-upload"
          />
          <button
            type="button"
            @click="triggerFileInput"
            class="upload-btn"
          >
            <span class="upload-icon">📄</span>
            Choose PDF File
          </button>
          <span v-if="selectedFile" class="file-name">{{ selectedFile.name }}</span>
        </div>
      </div>

      <!-- Second Row: URL Text Field -->
      <div class="row">
        <label class="row-label" for="url-input">Enter URL</label>
        <input
          id="url-input"
          v-model="url"
          type="url"
          placeholder="https://example.com"
          class="url-input"
        />
      </div>

      <!-- Third Row: Download Button -->
      <div class="row">
        <label class="row-label">Download</label>
        <button
          type="button"
          @click="handleDownload"
          class="download-btn"
          :disabled="!canDownload"
        >
          <span class="download-icon">⬇️</span>
          Download
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const fileInput = ref<HTMLInputElement | null>(null)
const selectedFile = ref<File | null>(null)
const url = ref('')

const triggerFileInput = () => {
  fileInput.value?.click()
}

const handleFileUpload = (event: Event) => {
  const target = event.target as HTMLInputElement
  if (target.files && target.files.length > 0 && target.files[0]) {
    selectedFile.value = target.files[0]
  }
  console.log(selectedFile.value)
}

const canDownload = computed(() => {
  return selectedFile.value !== null || url.value.trim() !== ''
})

const handleDownload = () => {
  if (selectedFile.value) {
    // Handle file download logic here
    const blob = new Blob([selectedFile.value], { type: 'application/pdf' })
    const downloadUrl = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = downloadUrl
    link.download = selectedFile.value.name
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(downloadUrl)
  } else if (url.value.trim()) {
    // Handle URL download logic here
    window.open(url.value, '_blank')
  }
}
</script>

<style scoped>
.page-content {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.form-container {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.row {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.row-label {
  font-weight: 600;
  color: #2d3748;
  font-size: 1rem;
}

.upload-wrapper {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.file-input {
  display: none;
}

.upload-btn,
.download-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 0.5rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.upload-btn:hover,
.download-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.download-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.upload-icon,
.download-icon {
  font-size: 1.2rem;
}

.file-name {
  color: #4a5568;
  font-size: 0.9rem;
  padding: 0.5rem 1rem;
  background: #edf2f7;
  border-radius: 0.5rem;
}

.url-input {
  padding: 0.75rem 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 0.5rem;
  font-size: 1rem;
  transition: border-color 0.2s, box-shadow 0.2s;
  width: 100%;
}

.url-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.url-input::placeholder {
  color: #a0aec0;
}

@media (max-width: 768px) {
  .page-content {
    padding: 1rem;
  }

  .upload-wrapper {
    flex-direction: column;
    align-items: stretch;
  }

  .upload-btn,
  .download-btn {
    width: 100%;
    justify-content: center;
  }
}
</style>
