```
<template>
  <div class="card mb-3">
    <div class="card-header">メール一覧</div>
    <div class="list-group list-group-flush">
      <a
        v-for="(item, index) in purchaseMails"
        :key="index"
        class="list-group-item list-group-item-action"
        @click="selectedPurchaseMail(item)"
      >
        <div class="d-flex w-100 justify-content-between align-items-center">
          <span class="me-auto">{{ item.title }}</span>
          <small>{{ formatDate(item.updatedDate) }}</small>
          <i
            class="oi oi-chevron-right mx-3"
            title="chevron-right"
            aria-hidden="true"
          ></i>
        </div>
      </a>
    </div>
    <purchase-mail-modal
      v-if="purchaseMailRef"
      :purchase-mail="purchaseMailRef"
      @close-modal="purchaseMailRef = null"
    />
  </div>
</template>

<script setup lang="ts">
import { formatDate } from '@/libs'
import { PurchaseMailType } from '@/models'
import { ref } from 'vue'

interface Props {
  purchaseMails: PurchaseMailType[] | null | undefined
}

defineProps<Props>()

const purchaseMailRef = ref<PurchaseMailType | null>(null)

const selectedPurchaseMail = (changeObj: PurchaseMailType) => {
  purchaseMailRef.value = changeObj
}
</script>
```




```
<template>
  <b-modal
    v-model="showModal"
    title="メール詳細"
    ok-title="戻る"
    ok-variant="secondary"
    size="lg"
    @hide="closeModal"
  >
    <div class="card">
      <div class="card-header d-flex align-items-center">
        <span>{{ purchaseMail?.title }}</span>
        <small class="ms-auto">
          {{ purchaseMail?.updatedDate && formatDate(purchaseMail.updatedDate) }}
        </small>
      </div>
      <div class="card-body">
        <pre>{{ purchaseMail?.body }}</pre>
      </div>
    </div>
  </b-modal>
</template>

<script setup lang="ts">
import { BModal } from 'bootstrap-vue-next'
import { formatDate } from '@/libs'
import { PurchaseMailType } from '@/models'
import { defineProps, ref } from 'vue'

interface Props {
  purchaseMail: PurchaseMailType
}

defineProps<Props>()

const showModal = ref(false)

const closeModal = () => {
  showModal.value = false
  emit('close-modal')
}
</script>
```