<template>
  <q-page class="flex flex-center">
    <div class="q-pa-md" style="width: 100%; max-width: 400px">
      <q-input
        v-model="ime"
        label="Unesite ime"
        outlined
        class="q-mb-md"
      />

      <q-btn
        label="Pozdrav"
        color="primary"
        class="q-mb-md"
        @click="pozdrav"
      />

      <q-card v-if="poruka">
        <q-card-section>
          {{ poruka }}
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const poruka = ref('')

function pozdrav() {
  poruka.value = 'Pozdrav, ' + ime.value + '!'
}
</script>