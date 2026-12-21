<template>
  <view class="page-container">
      <view class="topbar">
        <view class="back" @click="goBack">
          <view class="back-icon">
            <view class="back-chevron"></view>
          </view>
        </view>
        <view class="title">商品录入</view>
      </view>

      <scroll-view class="step-content" scroll-y>
      <view class="info-card">
        <text class="card-title">商品信息</text>
        <view class="info-row">
          <text class="label">运单号:</text>
          <text class="value">{{ packageNo }}</text>
        </view>
        <view class="info-row">
          <text class="label">商品号:</text>
          <view class="input-scan-wrap">
            <input class="form-input" v-model="item.itemNo" placeholder="请输入商品号" @blur="lookupSku" />
            <view class="scan-btn" @click="scanBarcode">
              <text class="scan-icon">📷</text>
              <text class="scan-text">扫码</text>
            </view>
          </view>
        </view>
        <view class="info-row">
          <text class="label">商品名:</text>
          <input class="form-input" v-model="item.sellerPart" placeholder="请输入商品名" />
        </view>

        <!-- 新增行: 类别(下拉) -->
        <view class="info-row">
          <text class="label">类别:</text>
          <view class="form-input picker-display editable" @click="openModal('dict', dictOptions.map(d=>d.dictName), '选择类别')">{{ selectedDictName }}</view>
        </view>

        <!-- 单独一行: Qty -->
        <view class="info-row">
          <text class="label">Qty:</text>
          <input class="form-input" type="number" v-model.number="item.qty" placeholder="数量" min="1" step="1" />
        </view>

        <!-- 新增行: 是否良品 -->
        <view class="info-row">
          <text class="label">是否良品:</text>
          <view class="radio-group">
            <view :class="['radio-item', item.isGood === 1 ? 'active' : '']" @click="item.isGood = 1">良品</view>
            <view :class="['radio-item', item.isGood === 0 ? 'active' : '']" @click="item.isGood = 0">次品</view>
          </view>
        </view>

        <!-- 新增行: 是否拆分 -->
        <view class="info-row">
          <text class="label">是否拆封:</text>
          <view class="radio-group">
            <view :class="['radio-item', item.isUnpacked === 0 ? 'active' : '']" @click="item.isUnpacked = 0">未拆封</view>
            <view :class="['radio-item', item.isUnpacked === 1 ? 'active' : '']" @click="item.isUnpacked = 1">已拆封</view>
          </view>
        </view>

        <!-- 新增行: 验货结果 -->
        <view class="info-row">
          <text class="label">验货结果:</text>
          <input class="form-input" v-model="item.iqcResult" placeholder="请输入验货结果" />
        </view>

        <!-- 新增行: 库位 -->
        <view class="info-row">
          <text class="label">库位 (Slot):</text>
          <view class="form-input picker-display editable" @click="openModal('slot', slotOptions.map(s=>s.slot), '选择库位')">{{ selectedSlotName }}</view>
        </view>
      </view>

      <view class="section">
        <text class="section-title">商品图片</text>
        <view class="photo-list">
          <view v-for="(img, index) in itemImages" :key="index" class="photo-item" @click="previewImageFull(img.imageUrl)">
            <image :src="img.thumbnailUrl || img.imageUrl" mode="aspectFill" />
            <view class="delete-btn" @click.stop="removeImage(index)">✕</view>
          </view>
          <view v-if="canAddMore" class="add-photo" @click="chooseImage">
            <text class="add-icon">+</text>
            <text class="add-text">添加照片</text>
          </view>
        </view>
      </view>

      <view class="action-btns">
        <button class="btn btn-default" @click="goBack">上一步</button>
        <button class="btn btn-save" :disabled="isSaving" @click="handleSave">保存</button>
        
        <button class="btn btn-primary" :disabled="isSaving" @click="handleNext">下一步</button>
      </view>
      <!-- reusable modal component -->
      <ModalPicker v-if="showModal" :show="showModal" :title="modalTitle" :list="modalList" @select="selectModal" @close="closeModal" />
    </scroll-view>
  </view>
</template>

<script setup>
import ModalPicker from '@/components/ModalPicker.vue'
import { ref, computed, onMounted, getCurrentInstance } from 'vue'
let route, router
try {
  // try to use vue-router injections when available
  // (works in H5 dev server). In some native runtimes injections may not be provided.
  // import is kept below to allow bundlers tree-shake; we call functions dynamically.
  // eslint-disable-next-line node/no-missing-import
  const { useRoute, useRouter } = require('vue-router')
  route = useRoute()
  router = useRouter()
} catch (err) {
  // fallback for uni-app native runtimes (HBuilder Android base)
  const pages = (typeof getCurrentPages === 'function') ? getCurrentPages() : []
  const current = pages[pages.length - 1] || {}
  const opts = current.options || {}
  route = { query: opts, params: opts }
  router = {
    push: (to) => {
      try {
        if (typeof to === 'string') return uni.navigateTo({ url: to })
        const url = to.path || to.url || to
        return uni.navigateTo({ url })
      } catch (e) { console.warn(e) }
    },
    replace: (to) => {
      try {
        if (typeof to === 'string') return uni.redirectTo({ url: to })
        const url = to.path || to.url || to
        return uni.redirectTo({ url })
      } catch (e) { console.warn(e) }
    },
    back: () => uni.navigateBack()
  }
}
import { ApiHelper } from '@/utils/apiHelper'
import { uploadFile, reassignAttachments } from '@/utils/uploadHelper'
import { useUserStore } from '@/stores/user'
import { smartBack } from '@/utils/navigation'
const userStore = useUserStore()

// make route params reactive — in some native runtimes route/options are only populated
const parcelId = ref((route && route.query && route.query.parcelId) || (route && route.params && route.params.parcelId) || '')
const packageNo = ref((route && route.query && route.query.packageNo) || (route && route.params && route.params.packageNo) || '')
// ownerId passed from the parcel create page (货主选择)，fallback null
const ownerIdFromRoute = ref((route && route.query && route.query.ownerId) || (route && route.params && route.params.ownerId) || null)

const item = ref({ itemNo: '', sellerPart: '', tempKey: '', receiveParcelId: parcelId.value || null, receivePackageNo: packageNo.value || '', dictId: null, qty: 1, isUnpacked: 0, isGood: 1, iqcResult: '', slot: '', ownerId: ownerIdFromRoute.value || null })
const itemImages = ref([])
const isSaving = ref(false)
const dictOptions = ref([])
const slotOptions = ref([])
const slotIndex = ref(0)

const canAddMore = computed(() => itemImages.value.length < 6)
const dictIndex = ref(0)
const selectedDictName = computed(() => {
  if (!dictOptions.value || !dictOptions.value.length) return ''
  const idx = dictIndex.value || 0
  const d = dictOptions.value[idx]
  return d ? d.dictName : ''
})
const selectedSlotName = computed(() => {
  if (!slotOptions.value || !slotOptions.value.length) return ''
  const idx = slotIndex.value || 0
  const s = slotOptions.value[idx]
  return s ? s.slot : ''
})

function onDictChange(e) {
  const idx = e && e.detail && typeof e.detail.value !== 'undefined' ? Number(e.detail.value) : 0
  dictIndex.value = idx
  const sel = dictOptions.value[idx]
  item.value.dictId = sel ? sel.dictId : null
}

// modal picker state for unified modal
const showModal = ref(false)
const modalList = ref([])
const modalTitle = ref('')
const modalField = ref('')

function openModal(field, list, title) {
  modalField.value = field
  modalList.value = Array.isArray(list) ? list : []
  modalTitle.value = title || ''
  showModal.value = true
}

function closeModal() { showModal.value = false }

function selectModal(idx) {
  if (modalField.value === 'dict') {
    dictIndex.value = idx
    const sel = dictOptions.value[idx]
    item.value.dictId = sel ? sel.dictId : null
  } else if (modalField.value === 'sku') {
    applySku(skuCandidates.value[idx])
  } else if (modalField.value === 'slot') {
    slotIndex.value = idx
    const sel = slotOptions.value[idx]
    item.value.slot = sel ? sel.slot : ''
  }
  showModal.value = false
}

function goBack() { smartBack() }

const skuCandidates = ref([])

function scanBarcode() {
  uni.scanCode({
    scanType: ['barCode'],
    success(res) {
      item.value.itemNo = res.result
      lookupSku()
    },
    fail(err) {
      if (err.errMsg !== 'scanCode:fail cancel') {
        uni.showToast({ title: '扫码失败', icon: 'none' })
      }
    }
  })
}

async function lookupSku() {
  const itemNo = item.value.itemNo
  const ownerId = ownerIdFromRoute.value
  if (!itemNo || !ownerId) return
  try {
    const res = await ApiHelper.get(`/skus/${ownerId}/${encodeURIComponent(itemNo)}`)
    if (res && res.code === 1 && res.data) {
      const skuList = Array.isArray(res.data) ? res.data : [res.data]
      if (skuList.length === 1) {
        applySku(skuList[0])
      } else if (skuList.length > 1) {
        skuCandidates.value = skuList
        openModal('sku', skuList.map(s => s.sellerPart || s.itemNo), '选择商品名')
      }
    }
  } catch (e) {
    console.warn('lookupSku failed', e)
  }
}

function applySku(sku) {
  if (!sku) return
  if (sku.sellerPart) item.value.sellerPart = sku.sellerPart
  if (sku.dictId) {
    item.value.dictId = sku.dictId
    const idx = dictOptions.value.findIndex(d => (d.dictId == sku.dictId) || (d.id == sku.dictId))
    if (idx >= 0) dictIndex.value = idx
  }
}

function previewImageFull(imageUrl) {
  if (!imageUrl) return
  const host = ApiHelper.getHost()
  const fullUrl = imageUrl.startsWith('http') ? imageUrl : (host + imageUrl)
  uni.previewImage({ urls: [fullUrl], current: fullUrl })
}

async function loadDicts() {
  try {
    const res = await ApiHelper.get('/dicts')
    if (res && res.code === 1 && Array.isArray(res.data)) {
      // filter dictGroup == 2 and isValid == 1
      dictOptions.value = res.data.filter(d => String(d.dictGroup) === '2' && (d.isValid === 1 || d.isValid === '1'))
    }
  } catch (err) {
    console.warn('loadDicts failed', err)
  }
}

async function loadSlots() {
  try {
    const res = await ApiHelper.get('/slots')
    if (res && res.code === 1 && Array.isArray(res.data)) {
      slotOptions.value = res.data
      // if item.slot is already set, find and set slotIndex
      if (item.value.slot) {
        const idx = slotOptions.value.findIndex(s => s.slot === item.value.slot)
        if (idx >= 0) slotIndex.value = idx
      }
    }
  } catch (err) {
    console.warn('loadSlots failed', err)
  }
}

      const recordedItemIds = ref([]) // store itemIds recorded when navigating between items so they can be updated on submit
async function chooseImage() {
  // If there's an existing itemId, confirm with the user before clearing it
  if (item.value.itemId) {
    try {
      const ans = await new Promise((resolve) => {
        uni.showModal({ title: '确认', content: '当前记录已保存（itemId=' + item.value.itemId + '）。要为新商品添加照片请先清空表单并开始新录入，是否清空并继续？', success: (r) => resolve(r) })
      })
      if (ans && ans.confirm) {
        handleNext()
      } else {
        return
      }
    } catch (e) { console.warn('chooseImage confirm failed', e); return }
  }

  // ensure a tempKey exists before selecting images so any server-side fallback matching can use it
  if (!item.value.tempKey) item.value.tempKey = 'tk_' + Date.now() + '_' + Math.floor(Math.random() * 1000000)
  uni.chooseImage({ count: 6 - itemImages.value.length, sizeType: ['compressed'], sourceType: ['camera','album'], success: async (res) => {
    for (const fp of res.tempFilePaths) {
      itemImages.value.push({ imageUrl: fp, thumbnailUrl: fp, uploaded: false, uploading: false })
    }
  }})
}

async function removeImage(index) {
  const img = itemImages.value[index]
  if (img.id && img.uploaded) {
    try { await ApiHelper.deleteImage(img.id) } catch(e) { console.warn(e) }
  }
  itemImages.value.splice(index,1)
}

async function uploadImage(filePath, recordId, tempKey) {
  // wrapper around shared upload helper — always try to include tempKey when available
  try {
    const data = await uploadFile(filePath, 'ITEM', (typeof recordId !== 'undefined' && recordId !== null) ? recordId : -1, 'ITEM_IMAGE', tempKey)
    return data
  } catch (err) {
    throw err
  }
}

async function handleSave() {
  if (isSaving.value) return
  isSaving.value = true
  uni.showLoading({ title: '保存中...' })
  try {
    // ensure tempKey for associating images if backend doesn't return id
    if (!item.value.tempKey) item.value.tempKey = 'tk_' + Date.now() + '_' + Math.floor(Math.random()*10000)

    // Determine slot value: if item.slot is empty, try to get from parcel
    let slotValue = item.value.slot || ''
    if (!slotValue && item.value.receiveParcelId) {
      try {
        const parcelRes = await ApiHelper.get('/parcels', { parcelId: item.value.receiveParcelId, pageSize: 1 })
        if (parcelRes && parcelRes.code === 1 && parcelRes.data) {
          const parcelData = Array.isArray(parcelRes.data) ? parcelRes.data[0] : 
                            Array.isArray(parcelRes.data.rows) ? parcelRes.data.rows[0] : 
                            parcelRes.data
          if (parcelData && parcelData.slot) {
            slotValue = parcelData.slot
          }
        }
      } catch (err) {
        console.warn('Failed to fetch parcel slot:', err)
      }
    }

    // prepare payload matching backend Item POJO
    const payload = {
      itemNo: item.value.itemNo,
      sellerPart: item.value.sellerPart,
      // saved items in the incoming-flow should be marked as received/entered (1)
      itemStatus: 1,
      // additional fields
      dictId: item.value.dictId || null,
      qty: parseInt(item.value.qty, 10) || 1,
      isUnpacked: item.value.isUnpacked == null ? 0 : item.value.isUnpacked,
      iqcResult: item.value.iqcResult || null,
      slot: slotValue,
      receiveParcelId: item.value.receiveParcelId,
      receive_parcel_id: item.value.receiveParcelId, // Add snake_case version for backend compatibility
      receivePackageNo: item.value.receivePackageNo,
      receive_package_no: item.value.receivePackageNo, // Add snake_case version for backend compatibility
      isGood: (typeof item.value.isGood === 'undefined' || item.value.isGood === null) ? 1 : Number(item.value.isGood),
      tempKey: item.value.tempKey,
      createBy: userStore.userInfo?.name,
      // new fields required: receivedDate (current date), keeperId (current user id), ownerId (from parcel), isPaid, isConsigned
      receivedDate: new Date().toISOString().split('T')[0],
      keeperId: userStore.userInfo?.id || (function(){ try { const s = uni.getStorageSync('loginUser'); return s? JSON.parse(s).id:null } catch(e){return null} })(),
      ownerId: ownerIdFromRoute && ownerIdFromRoute.value ? Number(ownerIdFromRoute.value) : (item.value.ownerId || null),
      isPaid: 0,
      isConsigned: 0
    }

    // determine create vs update
    let itemId = item.value.itemId || null
    let res
    const previousItemId = item.value.itemId || null
    
    // Debug logging to check receiveParcelId value
    console.debug('[handleSave] payload with receiveParcelId', { 
      receiveParcelId: payload.receiveParcelId, 
      receive_parcel_id: payload.receive_parcel_id,
      parcelId: parcelId.value,
      fullPayload: payload 
    })
    
    if (itemId) {
      // update existing item
      res = await ApiHelper.put('/items', { ...payload, itemId })
      console.debug('[handleSave] update item response', { previousItemId, res })
    } else {
      // create new item
      res = await ApiHelper.post('/items', payload)
      console.debug('[handleSave] create item response', { previousItemId, res })
    }
    if (!(res && res.code === 1)) throw new Error(res?.msg || '保存item失败')

    // try to obtain itemId: prefer response data, then fallback to querying by tempKey if available
    if (!itemId) {
      const created = res.data
      itemId = (created && (created.itemId || created.id)) || null
    if (!itemId && item.value.tempKey) {
      // attempt to query item by tempKey (backend may support query by tempKey)
      // narrow by receiveParcelId and createBy to avoid matching previous items
      try {
        const q = await ApiHelper.get('/items', { tempKey: item.value.tempKey, receiveParcelId: item.value.receiveParcelId, createBy: userStore.userInfo?.name || userStore.userInfo?.id, pageSize: 1 })
        if (q && q.code === 1 && q.data && Array.isArray(q.data.rows) && q.data.rows.length) {
          const found = q.data.rows[0]
          itemId = found.itemId || found.id || null
        }
      } catch (err) {
        console.warn('query by tempKey failed', err)
      }
    }
    }

    // if we have a numeric itemId, update local item and upload images using that id
    let recordIdForUpload = null
    if (itemId) {
      item.value.itemId = Number(itemId)
      recordIdForUpload = Number(itemId)
      // If the server returned an itemId we've already seen in this session,
      // abort to avoid uploading images that would be reassigned to the same record.
      if (recordedItemIds.value && recordedItemIds.value.includes(Number(itemId))) {
        console.error('[handleSave] server returned duplicate itemId for new create', { itemId, recordedItemIds: recordedItemIds.value })
        try { await new Promise((resolve) => uni.showModal({ title: '错误', content: '服务器返回重复的 itemId: ' + itemId + '，已停止本次保存并阻止图片上传，请检查服务端。', showCancel: false, success: () => resolve() })) } catch(e){}
        uni.hideLoading()
        isSaving.value = false
        return null
      }
      try { recordedItemIds.value.push(Number(itemId)) } catch(e){/* ignore */}
    }

    // upload images: if we have a numeric itemId, upload directly to that id and DO NOT include tempKey.
    // If no itemId yet (creating), upload as temporary: recordId = -1 and include tempKey so server can reassign later.
    for (const img of itemImages.value) {
      if (!img.uploaded && img.imageUrl) {
        try {
          // If a tempKey exists (client-generated, starts with 'tk_'), prefer temporary upload
          const hasClientTempKey = !!(item.value.tempKey && String(item.value.tempKey).startsWith('tk_'))
          const useTemp = hasClientTempKey || !itemId
          if (useTemp && itemId) console.warn('[parcel-incoming] forcing temporary upload despite existing itemId', { itemId, tempKey: item.value.tempKey })
          const uploadId = useTemp ? -1 : Number(itemId)
          const uploadTempKey = useTemp ? item.value.tempKey : null
          console.debug('[parcel-incoming] uploadImage call', { file: img.imageUrl, uploadId, uploadTempKey })
          const u = await uploadImage(img.imageUrl, uploadId, uploadTempKey)
          img.id = u.id
          const host = ApiHelper.getHost()
          img.imageUrl = u.imageUrl && u.imageUrl.startsWith('http') ? u.imageUrl : (host + (u.imageUrl || ''))
          img.thumbnailUrl = u.thumbnailUrl && u.thumbnailUrl.startsWith('http') ? u.thumbnailUrl : (host + (u.thumbnailUrl || u.imageUrl || ''))
          img.uploaded = true
        } catch (upErr) {
          console.warn('图片上传失败', upErr)
        }
      }
    }

    // best-effort: if we uploaded with a tempKey (or previously stored attachments exist under tempKey),
    // ask backend to reassign attachments to the created itemId so they are correctly bound.
    if (itemId && item.value.tempKey) {
      try {
        await reassignAttachments('ITEM', item.value.tempKey, itemId)
      } catch (bindErr) {
        console.warn('reassign attachments by tempKey failed (non-fatal)', bindErr)
      }
    }

    // no-op end of save

    uni.hideLoading()
    uni.showToast({ title: '保存成功', icon: 'success' })
    return itemId
  } catch(e) {
    console.error('保存item失败', e)
    uni.hideLoading()
    uni.showToast({ title: '保存失败: ' + (e?.message || ''), icon: 'none' })
    return null
  } finally { isSaving.value = false }
}



function handleNext() {
  // Do not auto-save on "下一步" — clear the form to enter a new item
  // reset fields but keep parcel association (receiveParcelId / receivePackageNo)
  item.value.itemNo = ''
  item.value.sellerPart = ''
  // reset selection fields to defaults
  item.value.qty = 1
  item.value.isGood = 1
  item.value.isUnpacked = 0
  item.value.iqcResult = ''
  // clear dict selection
  item.value.dictId = null
  dictIndex.value = 0
  // ensure we clear any existing itemId so next save will create a new item
  item.value.itemId = null
  // generate new tempKey for next item's images
  item.value.tempKey = 'tk_' + Date.now() + '_' + Math.floor(Math.random() * 10000)
  itemImages.value = []
  uni.showToast({ title: '可以录入下一个商品', icon: 'success' })
}

async function handleSubmit() {
  if (isSaving.value) return
  isSaving.value = true
  uni.showLoading({ title: '提交中...' })
    try {
      // ensure current item saved (will be saved with itemStatus = 1)
      await handleSave()

      // only update parcel status to 2 on submit (do not touch item statuses here)
      const currentDate = new Date().toISOString().split('T')[0]
      await ApiHelper.post('/parcels', { parcelId: parcelId.value, status: 2, receivedDate: currentDate })

      uni.hideLoading()
      uni.showToast({ title: '提交成功', icon: 'success' })
      setTimeout(async () => {
          // 跳转到待收包裹列表页面（该页面为 tabbar，需要使用 switchTab）
          try {
            await uni.switchTab({ url: '/pages/parcel-incoming/index' })
          } catch (navErr) {
            // fallback: log and attempt router navigation
            console.warn('switchTab failed, fallback to router:', navErr)
            try { router.push({ path: '/pages/parcel-incoming/index' }) } catch(e) { console.warn(e) }
          }
        }, 600)
  } catch(e) {
    console.error('提交失败', e)
    uni.hideLoading()
    uni.showToast({ title: '提交失败: ' + (e?.message || ''), icon: 'none' })
  } finally { isSaving.value = false }
}

onMounted(() => {
  loadDicts()
  loadSlots()
  // In some native runtimes the route/options may not be available at module-eval time.
  // Re-check current page options and populate reactive refs so template shows packageNo.
  try {
    if (typeof getCurrentPages === 'function') {
      const pages = getCurrentPages() || []
      const current = pages[pages.length - 1] || {}
      const opts = current.options || {}
      if (opts.parcelId) parcelId.value = opts.parcelId
      if (opts.packageNo) {
        try { packageNo.value = decodeURIComponent(opts.packageNo) } catch(e) { packageNo.value = opts.packageNo }
      }
          if (opts.ownerId) {
            ownerIdFromRoute.value = opts.ownerId
            try { item.value.ownerId = Number(opts.ownerId) } catch(e) { item.value.ownerId = opts.ownerId }
          }
      // ensure item model reflects the parcel association
      item.value.receiveParcelId = parcelId.value || item.value.receiveParcelId
      item.value.receivePackageNo = packageNo.value || item.value.receivePackageNo
    }
  } catch (e) { console.warn('populate route params failed', e) }
  // fallback: try reading from storage if route options were not populated (native bridge may drop query)
  try {
    if (!parcelId.value || !packageNo.value) {
      const stored = uni.getStorageSync && uni.getStorageSync('parcelTransfer')
      if (stored) {
        // stored may be JSON string or object depending on code elsewhere
        const data = (typeof stored === 'string') ? (function(){ try { return JSON.parse(stored) } catch(e){ return null } })() : stored
        if (data && (data.parcelId || data.packageNo)) {
          if (data.parcelId) parcelId.value = data.parcelId
          if (data.packageNo) {
            try { packageNo.value = decodeURIComponent(data.packageNo) } catch(e) { packageNo.value = data.packageNo }
          }
          if (data.ownerId) {
            ownerIdFromRoute.value = data.ownerId
            try { item.value.ownerId = Number(data.ownerId) } catch(e) { item.value.ownerId = data.ownerId }
          }
          item.value.receiveParcelId = parcelId.value || item.value.receiveParcelId
          item.value.receivePackageNo = packageNo.value || item.value.receivePackageNo
          // clear stored transfer to avoid reusing stale data
          try { uni.removeStorageSync && uni.removeStorageSync('parcelTransfer') } catch(e){}
        }
      }
    }
  } catch(e) { console.warn('storage fallback for parcelTransfer failed', e) }
  // Load parcel slot if not already set
  loadParcelSlot()
  // ensure we have a tempKey for this item session so image association can fallback reliably
  if (!item.value.tempKey) item.value.tempKey = 'tk_' + Date.now() + '_' + Math.floor(Math.random() * 1000000)
})

// Load slot from parcel if item.slot is empty
async function loadParcelSlot() {
  if (item.value.slot || !item.value.receiveParcelId) return
  try {
    const parcelRes = await ApiHelper.get('/parcels', { parcelId: item.value.receiveParcelId, pageSize: 1 })
    if (parcelRes && parcelRes.code === 1 && parcelRes.data) {
      const parcelData = Array.isArray(parcelRes.data) ? parcelRes.data[0] : 
                        Array.isArray(parcelRes.data.rows) ? parcelRes.data.rows[0] : 
                        parcelRes.data
      if (parcelData && parcelData.slot) {
        item.value.slot = parcelData.slot
        // Update slotIndex to match the loaded slot
        if (slotOptions.value && slotOptions.value.length) {
          const idx = slotOptions.value.findIndex(s => s.slot === parcelData.slot)
          if (idx >= 0) slotIndex.value = idx
        }
      }
    }
  } catch (err) {
    console.warn('Failed to load parcel slot:', err)
  }
}
</script>

<style lang="scss" scoped>
/* styles aligned with pages/parcel-add/create.vue */
.page-container { height:100vh; display:flex; flex-direction:column; background:#f8f8f8; padding-top:88rpx }
.topbar { height:88rpx; background:#082567; color:#fff; display:flex; align-items:center; justify-content:center; position:fixed; top:0; left:0; right:0; z-index:999 }
.topbar .title { color:#fff; font-size:34rpx; font-weight:700 }
.topbar .back { position:absolute; left:12rpx; top:50%; transform:translateY(-50%); z-index:1001; }
.topbar .back-icon { width:56rpx; height:56rpx; background:rgba(255,255,255,0.12); border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 6rpx 16rpx rgba(0,0,0,0.18); cursor:pointer }
.back-chevron{ width:18rpx; height:18rpx; border-top:4rpx solid #fff; border-left:4rpx solid #fff; transform:rotate(-45deg); margin-left:8rpx; box-sizing:border-box }
.step-content { flex:1; padding:20rpx; padding-bottom:20rpx }
.info-card { background:#fff; border-radius:16rpx; padding:30rpx; margin-bottom:20rpx }
.card-title { display:block; font-size:30rpx; font-weight:700; color:#333; margin-bottom:12rpx }
.info-row { display:flex; justify-content:flex-start; align-items:center; gap:12rpx; padding:9rpx 0; border-bottom:none; font-size:24rpx }
.info-row:last-child { padding-bottom:0 }
.label { width:160rpx; color:#666; margin-right:12rpx; text-align:left; font-size:26rpx !important }
.value { color:#333; font-size:22rpx }
.form-input { width:100%; flex:1; height:70rpx; border:none; border-bottom:1rpx solid #e6e6e6; border-radius:0; padding:0 8rpx; font-size:22rpx }
.input-scan-wrap { display:flex; flex:1; align-items:center; gap:10rpx }
.input-scan-wrap .form-input { width:auto; flex:1 }
.scan-btn { display:flex; align-items:center; gap:4rpx; padding:0 14rpx; height:60rpx; background:#f0f4ff; border-radius:8rpx; flex-shrink:0; cursor:pointer }
.scan-icon { font-size:28rpx; color:#409EFF; line-height:1 }
.scan-text { font-size:22rpx; color:#409EFF }
.section { background:#fff; border-radius:16rpx; padding:30rpx; margin-bottom:20rpx }
.photo-list { display:flex; flex-wrap:wrap; gap:20rpx }
.photo-item { width:200rpx; height:200rpx; border-radius:12rpx; position:relative; overflow:hidden }
.photo-item image{ width:100%; height:100% }
.delete-btn { position:absolute; top:-8rpx; right:-8rpx; width:38rpx; height:38rpx; background:#ff4d4f; color:#fff; border-radius:50%; text-align:center; line-height:38rpx; font-size:24rpx; z-index:10 }
.add-photo { width:200rpx; height:200rpx; border:2rpx dashed #ddd; border-radius:12rpx; display:flex; flex-direction:column; align-items:center; justify-content:center; color:#999 }
.add-icon { font-size:60rpx; line-height:1 }
.add-text { font-size:24rpx; margin-top:10rpx }
.action-btns { display:flex; gap:20rpx; padding:20rpx 0 0 0; margin-top:20rpx }
.action-btns .btn { flex:1; height:60rpx; line-height:60rpx; font-size:26rpx; border-radius:8rpx; border:none; padding:0 40rpx }
.btn-default { background:#fff; border:1rpx solid #ddd; color:#666 }
.btn-primary { background:#409EFF; color:#fff }
.btn-submit { background:#67C23A; color:#fff }

.two-col { display:flex; gap:10rpx }
.picker-display { height:70rpx; line-height:70rpx }
.radio-group { display:flex; gap:20rpx }
.radio-item { padding:10rpx 20rpx; border:1rpx solid #ddd; border-radius:8rpx; color:#666 }
.radio-item.active { background:#409EFF; color:#fff; border-color:#409EFF }
</style>