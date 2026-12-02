<template>
  <main class="checkout-page">
    <div class="checkout-wrap">
      <template v-if="state === 'loading'">
        <h1>Verificando su pago…</h1>
        <p>Un momento por favor, estamos confirmando la transacción con PayPhone.</p>
      </template>

      <template v-else-if="state === 'approved'">
        <h1>✅ ¡Pago confirmado!</h1>
        <div class="card receipt">
          <p><b>Gracias por su compra.</b> Su pedido ya está registrado y <b>lo estamos preparando</b>.</p>
          <div class="sum-row" v-if="result?.amount != null">
            <span>Monto pagado</span><span>${{ result.amount.toFixed(2) }}</span>
          </div>
          <div class="sum-row" v-if="result?.transactionId">
            <span>N.º de transacción</span><span>{{ result.transactionId }}</span>
          </div>
          <div class="sum-row" v-if="result?.authorizationCode">
            <span>Código de autorización</span><span>{{ result.authorizationCode }}</span>
          </div>
          <div class="sum-row" v-if="result?.cardBrand">
            <span>Tarjeta</span><span>{{ result.cardBrand }} •••• {{ result.lastDigits }}</span>
          </div>
        </div>
        <NuxtLink
          v-if="result?.orderCode"
          class="btn btn-primary"
          :to="`/pedido/${encodeURIComponent(result.orderCode)}`"
        >
          📦 Seguir mi pedido
        </NuxtLink>
        <p>
          Para coordinar la entrega, escríbanos por WhatsApp indicando su número de
          transacción y ciudad:
        </p>
        <a class="btn btn-outline" :href="waLink" target="_blank" rel="noopener">
          Coordinar entrega por WhatsApp
        </a>
      </template>

      <template v-else-if="state === 'unverified'">
        <h1>No pudimos verificar su pago</h1>
        <p>
          Hubo un problema de conexión al confirmar su transacción. <b>No vuelva a pagar todavía.</b>
          Si ve un cargo en su tarjeta, escríbanos por WhatsApp con este código y lo resolvemos de inmediato:
        </p>
        <p><b>{{ clientTxIdShown }}</b></p>
        <a class="btn btn-primary" :href="waLinkUnverified" target="_blank" rel="noopener">
          Escribir por WhatsApp
        </a>
      </template>

      <template v-else-if="state === 'failed'">
        <h1>El pago no se completó</h1>
        <p>
          Su tarjeta no fue debitada o la transacción fue rechazada
          <template v-if="result?.message">({{ result.message }})</template>.
          Puede intentarlo nuevamente.
        </p>
        <NuxtLink to="/pagar" class="btn btn-primary">Reintentar el pago</NuxtLink>
      </template>

      <template v-else>
        <h1>Enlace de pago inválido</h1>
        <p>No encontramos información de la transacción. Si usted realizó un pago y ve este mensaje, contáctenos por WhatsApp.</p>
        <NuxtLink to="/" class="btn btn-primary">Volver a la tienda</NuxtLink>
      </template>
    </div>
  </main>
</template>

<script setup lang="ts">
import { WHATSAPP } from '~/composables/useCart'

useHead({ title: 'Confirmación de pago — Popipet Ecoarena', meta: [{ name: 'robots', content: 'noindex' }] })

type ConfirmResult = {
  approved: boolean
  status: string
  transactionId: number | string
  authorizationCode: string | null
  amount: number | null
  cardBrand: string | null
  lastDigits: string | null
  message: string | null
  orderCode: string | null
}

const route = useRoute()
const { clear } = useCart()
const state = ref<'loading' | 'approved' | 'failed' | 'unverified' | 'invalid'>('loading')
const clientTxIdShown = ref('')
const txIdShown = ref('')
const result = ref<ConfirmResult | null>(null)

const waLink = computed(() => {
  const tx = result.value?.transactionId ?? ''
  const msg = encodeURIComponent(
    `Hola, acabo de pagar mi pedido de Popipet Ecoarena con tarjeta (transacción ${tx}). Mi ciudad de entrega es: `
  )
  return `https://wa.me/${WHATSAPP}?text=${msg}`
})

const waLinkUnverified = computed(() => {
  const msg = encodeURIComponent(
    `Hola, intenté pagar mi pedido de Popipet Ecoarena con tarjeta y la página no pudo verificar el pago. Código: ${clientTxIdShown.value} (transacción ${txIdShown.value}).`
  )
  return `https://wa.me/${WHATSAPP}?text=${msg}`
})

const sleep = (ms: number) => new Promise(r => setTimeout(r, ms))

onMounted(async () => {
  // Leer de window.location y NO de route.query: esta página está prerenderizada
  // y durante la hidratación Nuxt usa la ruta prerenderizada (sin query string),
  // así que route.query llega vacío en onMounted y el pago nunca se confirmaba.
  const params = new URLSearchParams(window.location.search)
  const id = Number(params.get('id') ?? route.query.id)
  const clientTxId = String(params.get('clientTransactionId') ?? route.query.clientTransactionId ?? '')
  if (!id || !clientTxId) {
    state.value = 'invalid'
    return
  }
  clientTxIdShown.value = clientTxId
  txIdShown.value = String(id)
  // PayPhone reversa el pago si no se confirma en 5 minutos: reintentar ante
  // errores de red/servidor en lugar de rendirse al primer fallo.
  const delays = [0, 2000, 4000, 8000, 15000]
  for (const d of delays) {
    if (d) await sleep(d)
    try {
      result.value = await $fetch<ConfirmResult>('/api/payphone/confirm', {
        method: 'POST',
        body: { id, clientTxId }
      })
      if (result.value.approved) {
        clear()
        state.value = 'approved'
      } else {
        state.value = 'failed'
      }
      return
    } catch (err) {
      console.error('[payphone] Falló la confirmación, reintentando…', err)
    }
  }
  state.value = 'unverified'
})
</script>

<style scoped>
.checkout-page {
  min-height: 70vh;
  padding: 120px 20px 60px;
}
.checkout-wrap {
  max-width: 560px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.receipt {
  padding: 20px;
}
.sum-row {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 6px 0;
}
</style>
