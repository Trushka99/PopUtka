<script setup lang="ts">
import { ref } from "vue";
import PayButton from "./PayButton.vue";
import PayClickButton from "./PayClickButton.vue";
import { useLangStore } from "@/stores/langStore";
import type { TTripCard } from "@/utils/types";
import Loading from "./Loading.vue";

import SuccessPayment from "./SuccessPayment.vue";
import { confirmBooking } from "@/api";
import FailPayment from "./FailPayment.vue";
const isOpen = ref(false);
const payStatus = ref<string>("");
const langStore = useLangStore();
const loading = ref<boolean>(false);
const paymentSuccess = ref(false);
const open = () => {
  // После неудачи при новом открытии снова показываем выбор способа оплаты
  if (payStatus.value === "error") payStatus.value = "";
  isOpen.value = true;
};
const close = () => (isOpen.value = false);
const { trip, bookingId } = defineProps<{
  trip: TTripCard;
  bookingId: string;
}>();
import { getPayment } from "@/api";
const paymentId = ref<string | null>(null);
let interval: ReturnType<typeof setInterval> | null = null;
const startPolling = (id: string) => {
  if (interval) clearInterval(interval);

  interval = setInterval(async () => {
    try {
      const res = await getPayment(id);

      const status = res.data.data.status;
      console.log(status);

      if (status === "paid" || status === "success") {
        clearInterval(interval!);
        interval = null;

        await confirmBooking(bookingId);

        paymentSuccess.value = true;

        payStatus.value = "success";
        loading.value = false;
      }

      if (
        status === "failed" ||
        status === "expired" ||
        status === "cancelled"
      ) {
        clearInterval(interval!);
        interval = null;

        payStatus.value = "error";
        loading.value = false;
      }
    } catch (error) {
      console.error("Polling error:", error);

      clearInterval(interval!);
      interval = null;

      payStatus.value = "error";
      loading.value = false;
    }
  }, 1000);
};
const handleSuccessClose = () => {
  if (paymentSuccess.value && trip.type === "trip") {
    const booking = trip.data.bookings.find((b: any) => b.id === bookingId);

    if (booking) {
      booking.status = "confirmed";
    }

    trip.data.status = "paid";
  }

  close();
};
const onPaymentCreated = (id: string) => {
  paymentId.value = id;
  loading.value = true;
  startPolling(id);
};
const onDialogChange = (value: boolean) => {
  if (value) return;

  if (payStatus.value === "success") {
    handleSuccessClose();
  } else {
    close();
  }
};
defineExpose({ open, close });
</script>

<template>
  <v-dialog
    v-model="isOpen"
    max-width="420"
    @update:model-value="onDialogChange"
    transition="scale-transition"
  >
    <div class="payment-modal">
      <Loading v-if="loading" />
      <SuccessPayment
        v-else-if="payStatus === 'success'"
        @close="handleSuccessClose"
      />
      <FailPayment
        v-else-if="payStatus === 'error'"
        @close="close"
        @retry="payStatus = ''"
      />
      <div v-else>
        <div class="modal-header">
          <h3>{{ langStore.t("paymentfor") }}</h3>
          <v-btn icon="mdi-close" variant="text" @click="close" />
        </div>

        <div class="modal-content">
          <p class="subtitle">{{ langStore.t("paymethod") }}</p>

          <PayButton
            @created="onPaymentCreated"
            :user="langStore.user"
            :id="trip.data.id"
          />
          <PayClickButton @created="onPaymentCreated" :id="trip.data.id" />
        </div>
      </div>
    </div>
  </v-dialog>
</template>
<style scoped lang="scss">
.payment-modal {
  background: linear-gradient(180deg, #ffffff, #f7fbff);
  border-radius: 20px;
  padding: 20px;

  box-shadow:
    0 20px 60px rgba(0, 0, 0, 0.25),
    0 4px 12px rgba(0, 0, 0, 0.08);

  animation: popIn 0.25s ease;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;

  h3 {
    font-size: 18px;
    font-weight: 700;
    color: #003d52;
  }
}

.modal-content {
  margin-top: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.subtitle {
  font-size: 13px;
  color: #6b8a99;
  margin-bottom: 6px;
}

@keyframes popIn {
  from {
    transform: scale(0.9);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}
</style>
