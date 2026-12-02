<script setup lang="ts">
import { computed } from "vue";
import { useLangStore } from "@/stores/langStore";
import PaymentResultCard from "./PaymentResultCard.vue";

const langStore = useLangStore();
const props = defineProps<{
  amount?: number;
  reason?: string;
}>();

const emit = defineEmits<{
  (e: "close"): void;
  (e: "retry"): void;
}>();

const time = new Date().toLocaleTimeString("ru-RU", {
  hour: "2-digit",
  minute: "2-digit",
});

const rows = computed(() => [
  {
    label: langStore.t("status"),
    value: langStore.t("status_unpaid"),
    accent: true,
  },
  { label: langStore.t("time"), value: time },
  ...(props.amount
    ? [{ label: langStore.t("sum"), value: `${props.amount} UZS` }]
    : []),
]);
</script>

<template>
  <PaymentResultCard
    variant="fail"
    :badge="langStore.t('paymentfail')"
    :title="langStore.t('pay_fail_title')"
    :text="props.reason || langStore.t('paymentfail3')"
    :rows="rows"
  >
    <template #actions>
      <button
        type="button"
        class="result-btn result-btn--primary"
        @click="emit('retry')"
      >
        {{ langStore.t("retry") }}
      </button>
      <button
        type="button"
        class="result-btn result-btn--ghost"
        @click="emit('close')"
      >
        {{ langStore.t("return") }}
      </button>
    </template>
  </PaymentResultCard>
</template>
