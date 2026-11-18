<template>
  <ItemService ref="svc" :keeperId="keeperId" :needChangeLabel="needChangeLabel" :isLabelChanged="isLabelChanged" />
</template>

<script setup>
import ItemService from '@/components/ItemService.vue'
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import { onLoad } from '@dcloudio/uni-app'
import { useUserStore } from '@/stores/user'

const svc = ref(null)
const keeperId = ref(null)
const needChangeLabel = ref(1)
const isLabelChanged = ref(0)
const userStore = useUserStore()

// onLoad fires before onMounted and reliably receives URL params on all platforms
onLoad((opts) => {
  if (!opts) return
  if (opts.keeperId != null) keeperId.value = opts.keeperId
  if (opts.needChangeLabel != null) needChangeLabel.value = opts.needChangeLabel
  if (opts.isLabelChanged != null) isLabelChanged.value = opts.isLabelChanged
})

function getCurrentUserId(){
  const uid = userStore.userInfo?.id || userStore.userInfo?.userId
  if (uid) return Number(uid)
  try{ const saved = uni.getStorageSync('loginUser'); if (saved){ const p = typeof saved === 'string' ? JSON.parse(saved) : saved; return Number(p?.id || p?.userId) } }catch(e){}
  return null
}

function _handleFocus() {
  try{
    const flag = (typeof uni !== 'undefined' && uni.getStorageSync) ? uni.getStorageSync('relabelRefresh') : null
    if (flag) {
      try{ uni.removeStorageSync && uni.removeStorageSync('relabelRefresh') } catch(e){}
      if (svc.value && svc.value.load) svc.value.load()
    }
  }catch(e){}
}

onMounted(async () => {
  // if keeperId not provided in URL, use current user
  if (!keeperId.value) {
    keeperId.value = getCurrentUserId()
  }
  // nextTick ensures props are propagated to child before load()
  await nextTick()
  if (svc.value && svc.value.load) svc.value.load()

  if (typeof window !== 'undefined') {
    window.removeEventListener('focus', _handleFocus)
    window.addEventListener('focus', _handleFocus)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') window.removeEventListener('focus', _handleFocus)
})
</script>

<style scoped>
/* page wrapper minimal styles */
</style>
