<template>
  <view class="service-container">
    <view class="topbar">
      <view class="back" @click="goBack">
        <view class="back-icon">
          <view class="back-chevron"></view>
        </view>
      </view>
      <view class="title">{{ pageTitle }}</view>
    </view>

    <view class="list-container">
      <view v-if="loading" class="loading">加载中...</view>
      <view v-else>
        <view v-if="rows.length === 0" class="empty">没有需要查验的商品</view>
        <view v-else>
          <view v-for="row in rows" :key="row.itemId || row.id" class="row-card" @click="openItem(row)">
            <view class="line1">
              <text class="itemno">{{ row.itemNo || '-' }}</text>
              <text class="dict">{{ row.dictName || row.category || '-' }}</text>
              <text class="qty">数量: {{ row.qty ?? row.quantity ?? '-' }}</text>
              <text class="status">{{ mapItemStatus(row.itemStatus) }}</text>
            </view>
            <view class="line2">
              <text class="sellpart">{{ row.sellerPart || row.mfrPart || '-' }}</text>
              <text class="isgood">{{ row.isGood===1 ? '良品' : (row.isGood===0 ? '次品' : '-') }}</text>
              <text class="owner">货主: {{ row.owner || row.ownerName || '-' }}</text>
              <text class="keeper">仓库: {{ row.keeper || row.keeperName || '-' }}</text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 换标扫描弹窗 -->
    <view v-if="showScanModal" class="scan-modal" @click.self="closeScanModal">
      <view class="scan-drawer">
        <view class="drawer-header">
          <text class="drawer-title">换标</text>
          <view class="close" @click="closeScanModal">
            <text class="close-x">✕</text>
          </view>
        </view>
        <view class="drawer-content">
          <view class="info-row">
            <text class="label">商品号:</text>
            <text class="value">{{ scanItem.itemNo || '-' }}</text>
          </view>
          <view class="info-row">
            <text class="label">新料号:</text>
            <text class="value">{{ scanItem.mfrPart || scanItem.sellerPart || '-' }}</text>
          </view>
          <view class="info-row">
            <text class="label">数量:</text>
            <text class="value">{{ scanItem.qty ?? scanItem.quantity ?? '-' }}</text>
          </view>
          <view class="info-row">
            <text class="label">换标费用:</text>
            <input class="fee-input" v-model="relabelFee" placeholder="0.00" @blur="formatRelabelFee" />
          </view>
          <view class="scan-row">
            <text class="label">扫描标签:</text>
            <input ref="scanInputRef" class="scan-input" v-model="scanValue" @confirm="handleScan" placeholder="请扫描或输入新料号" confirm-type="done" />
          </view>
          <view class="count-row">
            <text class="count-label">已扫描数量: {{ scannedCount }}</text>
            <text class="count-label">总数量: {{ scanItem.qty ?? scanItem.quantity ?? 0 }}</text>
          </view>
          <view v-if="showCompletedAlert" class="completed-alert">
            <text class="alert-text">该箱已换标完成</text>
          </view>
        </view>
        <view class="drawer-actions">
          <button class="btn" @click="closeScanModal">取消</button>
          <button class="btn primary" :disabled="!showCompletedAlert" @click="confirmRelabel">确认</button>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, nextTick, watch } from 'vue'
import { ApiHelper } from '@/utils/apiHelper'
import { useUserStore } from '@/stores/user'
import { smartBack } from '@/utils/navigation'

const props = defineProps({ keeperId: { type: [Number,String], default: null }, itemStatus: { type: [Number,String], default: null }, needTest: { type: [Number,String], default: null }, isTested: { type: [Number,String], default: null }, needRepair: { type: [Number,String], default: null }, isRepaired: { type: [Number,String], default: null }, needChangeLabel: { type: [Number,String], default: null }, isLabelChanged: { type: [Number,String], default: null } })

const rows = ref([])
const loading = ref(false)
const userStore = useUserStore()

// 换标扫描相关状态
const showScanModal = ref(false)
const scanItem = ref({})
const scanValue = ref('')
const scannedCount = ref(0)
const showCompletedAlert = ref(false)
const scanInputRef = ref(null)
const relabelFee = ref('')

const pageTitle = computed(() => {
  const base = '商品服务'
  try{
    if (props.needTest && Number(props.needTest) === 1) return base + ' - 测试'
    if (props.needRepair && Number(props.needRepair) === 1) return base + ' - 维修'
    if (props.needChangeLabel && Number(props.needChangeLabel) === 1) return base + ' - 换标'
    if (props.itemStatus !== null && Number(props.itemStatus) === 0) return base + ' - 查验'
  }catch(e){}
  return base
})

function getCurrentUserId(){
  const uid = userStore.userInfo?.id || userStore.userInfo?.userId
  if (uid) return Number(uid)
  try{ const saved = uni.getStorageSync('loginUser'); if (saved){ const p = typeof saved === 'string' ? JSON.parse(saved) : saved; return Number(p?.id || p?.userId) } }catch(e){}
  return null
}

function mapItemStatus(s){ const m = { 0: '检验中', 1: '已入库', 2: '已出库', 9: '异常' }; return m[s] || '-' }

function formatFee(fee){
  const num = Number(fee)
  if (isNaN(num)) return '0.00'
  return num.toFixed(2)
}

function formatRelabelFee(){
  const num = Number(relabelFee.value)
  if (!isNaN(num)) {
    relabelFee.value = num.toFixed(2)
  }
}

async function load(){
  loading.value = true
  rows.value = []
  try{
    const uid = props.keeperId ? Number(props.keeperId) : getCurrentUserId()
    const params = { page:1, pageSize: 10, keeperId: uid }
    if (props.itemStatus !== null && typeof props.itemStatus !== 'undefined') params.itemStatus = Number(props.itemStatus)
    if (props.needTest !== null && typeof props.needTest !== 'undefined') params.needTest = Number(props.needTest)
    if (props.isTested !== null && typeof props.isTested !== 'undefined') params.isTested = Number(props.isTested)
    if (props.needRepair !== null && typeof props.needRepair !== 'undefined') params.needRepair = Number(props.needRepair)
    if (props.isRepaired !== null && typeof props.isRepaired !== 'undefined') params.isRepaired = Number(props.isRepaired)
    if (props.needChangeLabel !== null && typeof props.needChangeLabel !== 'undefined') params.needChangeLabel = Number(props.needChangeLabel)
    if (props.isLabelChanged !== null && typeof props.isLabelChanged !== 'undefined') params.isLabelChanged = Number(props.isLabelChanged)
    const res = await ApiHelper.get('/items', params)
    if (res && res.code === 1 && res.data){ rows.value = res.data.rows || [] }
  }catch(e){ console.error('ItemService load failed', e) }
  finally{ loading.value = false }
}

// expose load so pages can refresh the list when returning
defineExpose({ load })

function openItem(row){
  try{
    const id = row.itemId || row.id
    if (!id) return
    // indicate navigation from ItemService so item-entry can hide step buttons
    // pass mode when this service was opened for test or repair
    let mode = ''
    try{ if (props.needTest && Number(props.needTest) === 1) mode = 'test'; else if (props.needRepair && Number(props.needRepair) === 1) mode = 'repair'; else if (props.needChangeLabel && Number(props.needChangeLabel) === 1) mode = 'relabel'; else if (props.itemStatus !== null && Number(props.itemStatus) === 0) mode = 'inspect' }catch(e){}
    const modePart = mode ? `&mode=${mode}` : ''
    // route to a dedicated test entry page for test mode
    if (mode === 'test') {
      uni.navigateTo({ url: `/pages/parcel-add/item-test-entry?itemId=${id}&fromService=1${modePart}` })
    } else if (mode === 'repair') {
      uni.navigateTo({ url: `/pages/parcel-add/item-repair-entry?itemId=${id}&fromService=1${modePart}` })
    } else if (mode === 'relabel') {
      // 换标模式打开扫描弹窗
      openScanModal(row)
    } else {
      uni.navigateTo({ url: `/pages/parcel-add/item-entry?itemId=${id}&fromService=1${modePart}` })
    }
  }catch(e){ console.warn(e) }
}

function goBack(){ smartBack() }

// 换标扫描相关函数
function openScanModal(row){
  scanItem.value = row
  scanValue.value = ''
  scannedCount.value = 0
  showCompletedAlert.value = false
  relabelFee.value = formatFee(row.otherFee)
  showScanModal.value = true
  nextTick(() => {
    focusScanInput()
  })
}

function closeScanModal(){
  showScanModal.value = false
  scanValue.value = ''
  scannedCount.value = 0
  showCompletedAlert.value = false
  relabelFee.value = ''
  scanItem.value = {}
}

function focusScanInput(){
  nextTick(() => {
    if (scanInputRef.value) {
      scanInputRef.value.focus()
    }
  })
}

function handleScan(){
  const targetLabel = scanItem.value.mfrPart || scanItem.value.sellerPart || ''
  const totalQty = Number(scanItem.value.qty ?? scanItem.value.quantity ?? 0)
  
  // 已达到总数，停止计数
  if (scannedCount.value >= totalQty) {
    scanValue.value = ''
    focusScanInput()
    return
  }
  
  // 比对扫描值
  if (scanValue.value.trim() === targetLabel.trim()) {
    scannedCount.value++
    scanValue.value = ''
    focusScanInput()
    
    // 达到总数显示完成提示
    if (scannedCount.value >= totalQty) {
      showCompletedAlert.value = true
    }
  } else {
    // 不匹配，清空但不提示
    scanValue.value = ''
    focusScanInput()
  }
}

async function confirmRelabel(){
  try{
    const res = await ApiHelper.put('/items', {
      itemId: scanItem.value.itemId,
      isLabelChanged: 1,
      otherFee: Number(relabelFee.value) || 0
    })
    if (res && res.code === 1) {
      uni.showToast({ title: '换标完成', icon: 'success' })
      closeScanModal()
      load()
    } else {
      uni.showToast({ title: res?.msg || '更新失败', icon: 'none' })
    }
  }catch(e){
    console.error('confirmRelabel failed', e)
    uni.showToast({ title: '更新失败', icon: 'none' })
  }
}

// 监听弹窗打开，自动聚焦
watch(() => showScanModal.value, (newVal) => {
  if (newVal) {
    nextTick(() => {
      focusScanInput()
    })
  }
})

// load() is called by the parent page (item-service/index.vue) after parsing route params
// do NOT call load() here — that would fire before the parent sets keeperId/itemStatus props
</script>

<style scoped>
.service-container{ height:100vh; background:#f8f8f8; padding-top:88rpx }
.topbar{ height:88rpx; background:#082567; color:#fff; display:flex; align-items:center; justify-content:center; position:fixed; top:0; left:0; right:0; z-index:999 }
.title{ color:#fff; font-size:34rpx; font-weight:700 }
.topbar .back { position:absolute; left:12rpx; top:50%; transform:translateY(-50%); z-index:1001 }
.topbar .back-icon { width:56rpx; height:56rpx; background:rgba(255,255,255,0.12); border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 6rpx 16rpx rgba(0,0,0,0.18); cursor:pointer }
.back-chevron{ width:18rpx; height:18rpx; border-top:4rpx solid #fff; border-left:4rpx solid #fff; transform:rotate(-45deg); margin-left:8rpx; box-sizing:border-box }
.list-container{ padding:20rpx; padding-top:40rpx }
.row-card{ background:#fff; padding:14rpx; border-radius:8rpx; margin-bottom:12rpx }
.line1{ display:flex; gap:6rpx; align-items:center; margin-bottom:8rpx }
.line2{ display:flex; gap:12rpx; align-items:center }
.itemno{ color:#409EFF; width:240rpx }
.dict{ width:160rpx; color:#666 }
.qty{ width:110rpx; color:#666 }
.status{ width:80rpx; color:#666 }
.sellpart{ flex:0.85; color:#333 }
.isgood{ width:80rpx; text-align:center }
.owner{ width:160rpx; color:#666 }
.keeper{ width:160rpx; color:#666 }
.empty{ text-align:center; color:#999; padding:60rpx 0 }
.loading{ text-align:center; color:#666 }

/* 换标扫描弹窗样式 */
.scan-modal{ position:fixed; top:0; left:0; right:0; bottom:0; background:rgba(0,0,0,0.5); z-index:1000; display:flex; align-items:center; justify-content:center }
.scan-drawer{ background:#fff; width:600rpx; border-radius:16rpx; overflow:hidden }
.drawer-header{ display:flex; align-items:center; justify-content:space-between; padding:30rpx; border-bottom:1rpx solid #eee }
.drawer-title{ font-size:32rpx; font-weight:700; color:#333 }
.close{ width:56rpx; height:56rpx; display:flex; align-items:center; justify-content:center }
.close-x{ font-size:40rpx; color:#999 }
.drawer-content{ padding:30rpx }
.info-row{ display:flex; align-items:center; margin-bottom:20rpx }
.info-row .label{ width:140rpx; color:#666; font-size:26rpx }
.info-row .value{ flex:1; color:#333; font-size:26rpx }
.info-row .fee-input{ flex:1; height:60rpx; border:1rpx solid #ddd; border-radius:8rpx; padding:0 20rpx; font-size:26rpx }
.scan-row{ display:flex; align-items:center; margin-bottom:20rpx }
.scan-row .label{ width:140rpx; color:#666; font-size:26rpx }
.scan-input{ flex:1; height:70rpx; border:1rpx solid #ddd; border-radius:8rpx; padding:0 20rpx; font-size:26rpx }
.count-row{ display:flex; justify-content:space-between; margin-bottom:20rpx }
.count-label{ font-size:26rpx; color:#666 }
.completed-alert{ background:#e6f7ff; border:1rpx solid #91d5ff; border-radius:8rpx; padding:20rpx; text-align:center }
.alert-text{ color:#1890ff; font-size:26rpx }
.drawer-actions{ display:flex; gap:20rpx; padding:20rpx 30rpx 30rpx; border-top:1rpx solid #eee }
.drawer-actions .btn{ flex:1; height:70rpx; line-height:70rpx; border-radius:8rpx; font-size:28rpx; border:none }
.drawer-actions .btn.primary{ background:#409EFF; color:#fff }
.drawer-actions .btn:disabled{ background:#ccc; color:#fff }
</style>
