<template>
  <div class="row justify-center items-start q-gutter-sm q-mt-md">
    <q-input
      v-model="timestamp"
      dense
      outlined
      label="Date and time (YYYY-MM-DD HH:mm:ss)"
      placeholder="2026-01-15 12:30:00"
      style="width: 300px"
      :error="!! error"
      :error-message="error"
    />
    <q-btn
      outline
      color="primary"
      label="Now"
      style="height: 40px"
      @click="setNow"
    />
  </div>
  <qr-code
    v-if="barcode"
    :barcode="barcode"
    title="Set Timestamp"
    class="q-ma-lg"
  />
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

import QrCode from '../qrcode.vue'

function formatLocalTimestamp(date: Date): string {
  const pad = (value: number): string => value.toString().padStart(2, '0')
  const year = date.getFullYear().toString().padStart(4, '0')
  const month = pad(date.getMonth() + 1)
  const day = pad(date.getDate())
  const hours = pad(date.getHours())
  const minutes = pad(date.getMinutes())
  const seconds = pad(date.getSeconds())
  return `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`
}

function parseTimestamp(value: string): string | null {
  const match = /^(\d{4})-(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2})$/.exec(value.trim())
  if (! match) return null

  const [ , yearStr, monthStr, dayStr, hourStr, minuteStr, secondStr ] = match
  const year = Number(yearStr)
  const month = Number(monthStr)
  const day = Number(dayStr)
  const hour = Number(hourStr)
  const minute = Number(minuteStr)
  const second = Number(secondStr)

  if ((year < 2000) || (year > 2100)) return null
  if ((month < 1) || (month > 12)) return null
  if ((hour > 23) || (minute > 59) || (second > 59)) return null

  const check = new Date(year, month - 1, day)
  if (
    (check.getFullYear() !== year) ||
    (check.getMonth() !== (month - 1)) ||
    (check.getDate() !== day)
  ) {
    return null
  }

  return `${yearStr}${monthStr}${dayStr}${hourStr}${minuteStr}${secondStr}`
}

const timestamp = ref<string>(formatLocalTimestamp(new Date()))

const parsed = computed(() => parseTimestamp(timestamp.value))
const barcode = computed(() => parsed.value ? `%%SpecCode88${parsed.value}` : null)
const error = computed(() => {
  if (! timestamp.value.trim()) return undefined
  return parsed.value ? undefined : 'Use YYYY-MM-DD HH:mm:ss with a valid date between 2000 and 2100'
})

function setNow(): void {
  timestamp.value = formatLocalTimestamp(new Date())
}
</script>
