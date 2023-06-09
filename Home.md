<template>
  <div class="card mb-3">
    <div class="card-header">メール一覧</div>
    <div class="list-group list-group-flush">
      <a
        v-for="(item, index) in purchaseMails"
        :key="index"
        v-b-modal.purchase-mail-modal
        class="list-group-item list-group-item-action"
        @click="selectedPurchaseMail(item)"
      >
        <div class="d-flex w-100 _justify-content-between align-items-center">
          <span class="me-auto">{{ item.title }}</span>
          <small>{{ formatDate(item.updatedDate) }}</small>
          <i
            class="oi oi-chevron-right mx-3"
            title="chevron-right"
            aria-hidden="true"
          />
        </div>
      </a>
    </div>
    <purchase-mail v-if="purchaseMailRef" :purchase-mail="purchaseMailRef" />
  </div>
</template>
<script setup lang="ts">
import { formatDate } from '@/libs'
import { PurchaseMailType } from '@/models'
import { PurchaseMail } from '@/shared'

interface Props {
  purchaseMails: PurchaseMailType[] | null | undefined
}

defineProps<Props>()

const purchaseMailRef = ref<PurchaseMailType>()

const selectedPurchaseMail = (changeObj: PurchaseMailType) => {
  purchaseMailRef.value = changeObj
}
</script>


vue3で書かれた上記のcomponentから以下のcomponentを呼び出しているが、v-b-modalを使わない書き方に変えたい。できますか？

<template>
  <b-modal
    id="purchase-mail-modal"
    :ok-only="true"
    title="メール詳細"
    ok-title="戻る"
    ok-variant="secondary"
    size="lg"
  >
    <div class="card">
      <div class="card-header d-flex align-items-center">
        <span>{{ purchaseMail.title }}</span>
        <small class="ms-auto">
          {{
            purchaseMail?.updatedDate && formatDate(purchaseMail.updatedDate)
          }}
        </small>
      </div>
      <div class="card-body">
        <pre>{{ purchaseMail.body }}</pre>
      </div>
    </div>
  </b-modal>
</template>
<script setup lang="ts">
import { BModal } from 'bootstrap-vue-next'
import { formatDate } from '@/libs'
import { PurchaseMailType } from '~/models/purchase-detail/purchase-detail.model'

interface Props {
  purchaseMail: PurchaseMailType
}

defineProps<Props>()
</script>
