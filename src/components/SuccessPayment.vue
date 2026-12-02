<script setup lang="ts">
import { computed } from "vue";
import { useLangStore } from "@/stores/langStore";
import PaymentResultCard from "./PaymentResultCard.vue";

const props = defineProps<{ amount?: number }>();
const emit = defineEmits<{ (e: "close"): void }>();
const langStore = useLangStore();

const time = new Date().toLocaleTimeString("ru-RU", {
  hour: "2-digit",
  minute: "2-digit",
});

const rows = computed(() => [
  { label: langStore.t("status"), value: langStore.t("status_paid"), accent: true },
  { label: langStore.t("time"), value: time },
  ...(props.amount
    ? [{ label: langStore.t("sum"), value: `${props.amount} UZS` }]
    : []),
]);
</script>

<template>
  <PaymentResultCard
    variant="ok"
    :badge="langStore.t('paymentsuc')"
    :title="langStore.t('pay_ok_title')"
    :text="langStore.t('Approved')"
    :rows="rows"
  >
    <template #actions>
      <button
        type="button"
        class="result-btn result-btn--primary"
        @click="emit('close')"
      >
        {{ langStore.t("return") }}
      </button>
    </template>
  </PaymentResultCard>
</template>
