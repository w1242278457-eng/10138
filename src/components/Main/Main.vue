<template>
  <header>
    <section class="upload-list">
      <div class="item">
        <t-input-adornment>
          <template #append>
            <t-upload
              accept="image/*"
              :showUploadProgress="false"
              :useMockProgress="false"
              :autoUpload="false"
              theme="custom"
              :onChange="alipayChange"
              :trigger-button-props="{ theme: 'primary', variant: 'base' }"
            />
          </template>
          <t-input
            :status="alipayValidationStatus === 'success' ? 'success' : alipayValidationStatus === 'error' ? 'error' : ''"
            readonly
            v-model="alipayVal"
            placeholder="请上传 支付宝 收款码"
          />
        </t-input-adornment>
        <div v-if="alipayValidationStatus === 'error'" class="validation-error">
          <span class="error-icon">⚠️</span>
          <span class="error-text">{{ alipayErrorMessage }}</span>
        </div>
        <div v-else-if="alipayValidationStatus === 'success'" class="validation-success">
          <span class="success-icon">✅</span>
          <span class="success-text">支付宝收款码验证通过</span>
        </div>
      </div>
      <div class="item">
        <t-input-adornment>
          <template #append>
            <t-upload
              accept="image/*"
              :showUploadProgress="false"
              :useMockProgress="false"
              :autoUpload="false"
              theme="custom"
              :onChange="wechatChange"
              :trigger-button-props="{ theme: 'success', variant: 'base' }"
            />
          </template>
          <t-input
            :status="wechatValidationStatus === 'success' ? 'success' : wechatValidationStatus === 'error' ? 'error' : ''"
            readonly
            v-model="wechatVal"
            placeholder="请上传 微信 收款码"
          />
        </t-input-adornment>
        <div v-if="wechatValidationStatus === 'error'" class="validation-error">
          <span class="error-icon">⚠️</span>
          <span class="error-text">{{ wechatErrorMessage }}</span>
        </div>
        <div v-else-if="wechatValidationStatus === 'success'" class="validation-success">
          <span class="success-icon">✅</span>
          <span class="success-text">微信收款码验证通过</span>
        </div>
      </div>
      <div class="item flex">
        <t-radio-group size="small" v-model="themeStatus">
          <t-radio-button value="none">默认</t-radio-button>
          <t-radio-button value="theme_a">主题A</t-radio-button>
          <t-radio-button value="theme_b">主题B</t-radio-button>
          <t-radio-button value="theme_c">主题C</t-radio-button>
          <t-radio-button value="theme_d">主题D</t-radio-button>
        </t-radio-group>
      </div>
    </section>
    <t-card class="alipay-hide">
      <span class="title">缺省比例</span>
      <t-slider v-model="qrHideSize" :onChange="alipayHideChange" />
    </t-card>
  </header>
  <main :class="{ show: wechatQrcodeImg && alipayQrcodeImg && canGenerateQrcode.success }">
    <div class="qr-main" :class="themeStatus" ref="qrcodeDom">
      <img class="wechat-qr" :src="wechatQrcodeImg" crossorigin="anonymous" />
      <img class="alipay-qr" :src="alipayQrcodeImg" crossorigin="anonymous" />
    </div>
    <t-button 
      theme="success" 
      size="large" 
      class="download-qrcode" 
      :onClick="downloadQrcode"
      :disabled="!canGenerateQrcode.success"
    >
      <template #icon>
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <path stroke="none" d="M0 0h24v24H0z" fill="none" />
          <path d="M19 18a3.5 3.5 0 0 0 0 -7h-1a5 4.5 0 0 0 -11 -2a4.6 4.4 0 0 0 -2.1 8.4" />
          <path d="M12 13l0 9" />
          <path d="M9 19l3 3l3 -3" />
        </svg>
      </template>
      下载二维码
    </t-button>
  </main>
</template>
<script lang="ts" setup>
import { ref, onMounted, computed } from 'vue'
import html2canvas from 'html2canvas'
import jsQR from 'jsqr'
import QrCode from 'qrcode'
import { NotifyPlugin } from 'tdesign-vue-next'

type QrCodeType = 'wechat' | 'alipay' | 'unknown'

interface QrValidationResult {
  success: boolean
  codeType: QrCodeType
  content: string | null
  errorMessage?: string
}

interface ImageValidationResult {
  success: boolean
  errorMessage?: string
}

interface UploadRecord {
  fileHash: string
  qrContent: string
  codeType: QrCodeType
  file: File | null
}

//  是否美化
const themeStatus = ref<string>('none')

//  上传支付宝收款码
const alipayFileList = ref<any>()
const alipayVal = ref<any>()
const alipayQrcodeImg = ref<string>()
const alipayValidationStatus = ref<'none' | 'success' | 'error'>('none')
const alipayErrorMessage = ref<string>('')
const alipayUploadRecord = ref<UploadRecord | null>(null)

// 支付宝收款码白名单 - 更严格的匹配规则
const alipayPatterns = [
  /^https?:\/\/qr\.alipay\.com\/[a-zA-Z0-9]+/,
  /^https?:\/\/qr\.alipay\.com\/bax\d+/,
  /^alipay:\/\/platformapi\/startapp\?appId=\d+&sourceId=/,
]

//  上传微信收款码
const wechatFileList = ref<any>()
const wechatVal = ref<any>()
const wechatQrcodeImg = ref<string>()
const wechatValidationStatus = ref<'none' | 'success' | 'error'>('none')
const wechatErrorMessage = ref<string>('')
const wechatUploadRecord = ref<UploadRecord | null>(null)

// 微信收款码白名单 - 更严格的匹配规则
const wechatPatterns = [
  /^wxp:\/\/[a-zA-Z0-9]+/,
  /^https?:\/\/wx\.tenpay\.com\/qrcode\?[a-zA-Z0-9]+/,
  /^https?:\/\/payapp\.weixin\.qq\.com\/qrcode\/[a-zA-Z0-9]+/,
  /^https?:\/\/weixin\.qq\.com\/mwebpay\?/,
]

// 配置参数
const MAX_FILE_SIZE = 5 * 1024 * 1024 // 5MB
const MAX_IMAGE_DIMENSION = 4000 // 最大宽高
const MIN_IMAGE_DIMENSION = 100 // 最小宽高

const getTypeDisplayName = (type: QrCodeType): string => {
  switch (type) {
    case 'wechat': return '微信收款码'
    case 'alipay': return '支付宝收款码'
    default: return '未知类型码'
  }
}

const getOppositeType = (type: QrCodeType): QrCodeType => {
  return type === 'wechat' ? 'alipay' : 'wechat'
}

// 计算文件哈希用于检测重复上传
const getFileHash = async (file: File): Promise<string> => {
  return new Promise((resolve) => {
    const reader = new FileReader()
    reader.onload = () => {
      const buffer = reader.result as ArrayBuffer
      const bytes = new Uint8Array(buffer.slice(0, Math.min(buffer.byteLength, 10000)))
      let hash = 0
      for (let i = 0; i < bytes.length; i++) {
        hash = ((hash << 5) - hash) + bytes[i]
        hash = hash & hash
      }
      resolve(`${file.name}-${file.size}-${hash}`)
    }
    reader.readAsArrayBuffer(file)
  })
}

// 检测图片是否有透明背景
const hasTransparentBackground = (image: HTMLImageElement): boolean => {
  const canvas = document.createElement('canvas')
  const context = canvas.getContext('2d')!
  canvas.width = Math.min(image.width, 200)
  canvas.height = Math.min(image.height, 200)
  context.drawImage(image, 0, 0, canvas.width, canvas.height)
  const imageData = context.getImageData(0, 0, canvas.width, canvas.height)
  for (let i = 3; i < imageData.data.length; i += 4) {
    if (imageData.data[i] < 255) {
      return true
    }
  }
  return false
}

// 图片预验证 - 增强版，确保所有问题都被拦截
const validateImage = async (file: File): Promise<ImageValidationResult> => {
  if (!file) {
    return { success: false, errorMessage: '请选择图片文件' }
  }

  if (!(file instanceof File)) {
    return { success: false, errorMessage: '无效的文件格式' }
  }

  if (file.size === 0) {
    return { success: false, errorMessage: '文件为空，请重新选择' }
  }

  const validTypes = ['image/jpeg', 'image/jpg', 'image/png', 'image/gif', 'image/bmp', 'image/webp']
  if (!validTypes.includes(file.type)) {
    return { 
      success: false, 
      errorMessage: `不支持的图片格式（当前格式：${file.type || '未知'}），请上传 jpg/png/gif/bmp/webp 格式的图片` 
    }
  }

  if (file.size > MAX_FILE_SIZE) {
    const sizeMB = (file.size / 1024 / 1024).toFixed(2)
    return { 
      success: false, 
      errorMessage: `图片文件过大（${sizeMB}MB），超过限制 5MB。请压缩图片或选择更小的图片。` 
    }
  }

  return new Promise((resolve) => {
    const image = new Image()
    image.onload = () => {
      if (image.width < MIN_IMAGE_DIMENSION || image.height < MIN_IMAGE_DIMENSION) {
        resolve({ 
          success: false, 
          errorMessage: `图片尺寸过小（${image.width}x${image.height}），最小需要 ${MIN_IMAGE_DIMENSION}x${MIN_IMAGE_DIMENSION}。请上传清晰且尺寸足够的二维码图片。` 
        })
        return
      }

      if (image.width > MAX_IMAGE_DIMENSION || image.height > MAX_IMAGE_DIMENSION) {
        resolve({ 
          success: false, 
          errorMessage: `图片尺寸过大（${image.width}x${image.height}），最大限制 ${MAX_IMAGE_DIMENSION}x${MAX_IMAGE_DIMENSION}。请压缩图片尺寸后重新上传。` 
        })
        return
      }

      if (hasTransparentBackground(image)) {
        resolve({ 
          success: false, 
          errorMessage: '检测到图片带有透明背景。透明背景会导致二维码识别不稳定，生成的二合一码可能无法扫码。请使用白色背景的截图或重新保存为非透明格式。' 
        })
        return
      }

      resolve({ success: true })
    }
    image.onerror = () => {
      resolve({ success: false, errorMessage: '图片加载失败，请确认文件是有效的图片格式，且文件未损坏。' })
    }
    image.src = URL.createObjectURL(file)
  })
}

// 检测二维码类型
const detectQrCodeType = (content: string): QrCodeType => {
  if (!content) return 'unknown'
  const lowerContent = content.toLowerCase()
  
  for (const pattern of wechatPatterns) {
    if (pattern.test(content) || pattern.test(lowerContent)) {
      return 'wechat'
    }
  }
  
  for (const pattern of alipayPatterns) {
    if (pattern.test(content) || pattern.test(lowerContent)) {
      return 'alipay'
    }
  }
  
  if (wechatWhiteList.some((i) => lowerContent.includes(i.toLowerCase()))) {
    return 'wechat'
  }
  
  if (alipayWhiteList.some((i) => lowerContent.includes(i.toLowerCase()))) {
    return 'alipay'
  }
  
  return 'unknown'
}

// 兼容旧版白名单
const alipayWhiteList = ['alipay.com']
const wechatWhiteList = ['wxp://', 'weixin.qq.com', 'wechatpay.cn', 'wx.tenpay.com', 'payapp.weixin.qq.com']

// 检测是否重复上传（基于文件哈希和二维码内容双重检测）
const checkDuplicateUpload = async (
  file: File, 
  currentType: QrCodeType, 
  qrContent?: string
): Promise<{ isDuplicate: boolean; duplicateType: QrCodeType | null; duplicateReason: 'file' | 'content' | null }> => {
  const fileHash = await getFileHash(file)
  
  const currentRecord = currentType === 'wechat' ? wechatUploadRecord.value : alipayUploadRecord.value
  const oppositeRecord = currentType === 'wechat' ? alipayUploadRecord.value : wechatUploadRecord.value
  
  if (currentRecord) {
    if (currentRecord.fileHash === fileHash) {
      return { isDuplicate: true, duplicateType: currentType, duplicateReason: 'file' }
    }
    if (qrContent && currentRecord.qrContent === qrContent) {
      return { isDuplicate: true, duplicateType: currentType, duplicateReason: 'content' }
    }
  }
  
  if (oppositeRecord) {
    if (oppositeRecord.fileHash === fileHash) {
      return { isDuplicate: true, duplicateType: getOppositeType(currentType), duplicateReason: 'file' }
    }
    if (qrContent && oppositeRecord.qrContent === qrContent) {
      return { isDuplicate: true, duplicateType: getOppositeType(currentType), duplicateReason: 'content' }
    }
  }
  
  return { isDuplicate: false, duplicateType: null, duplicateReason: null }
}

// 保存上传记录
const saveUploadRecord = async (file: File, type: QrCodeType, qrContent: string, detectedType: QrCodeType) => {
  const fileHash = await getFileHash(file)
  const record: UploadRecord = {
    fileHash,
    qrContent,
    codeType: detectedType,
    file
  }
  
  if (type === 'wechat') {
    wechatUploadRecord.value = record
  } else if (type === 'alipay') {
    alipayUploadRecord.value = record
  }
}

// 完整清除上传状态（验证失败时必须调用，防止残留数据进入生成流程）
const clearUploadState = (type: QrCodeType) => {
  if (type === 'wechat') {
    wechatValidationStatus.value = 'none'
    wechatErrorMessage.value = ''
    wechatUploadRecord.value = null
    wechatVal.value = undefined
    wechatQrcodeImg.value = undefined
    wechatFileList.value = undefined
  } else if (type === 'alipay') {
    alipayValidationStatus.value = 'none'
    alipayErrorMessage.value = ''
    alipayUploadRecord.value = null
    alipayVal.value = undefined
    alipayQrcodeImg.value = undefined
    alipayFileList.value = undefined
  }
}

// 显示验证错误 - 并立即清除相关状态
const showValidationError = (type: QrCodeType, message: string, preserveOldValue: boolean = false) => {
  if (!preserveOldValue) {
    clearUploadState(type)
  }
  
  if (type === 'wechat') {
    wechatValidationStatus.value = 'error'
    wechatErrorMessage.value = message
  } else if (type === 'alipay') {
    alipayValidationStatus.value = 'error'
    alipayErrorMessage.value = message
  }
  
  NotifyPlugin.error({
    title: `${getTypeDisplayName(type)}验证失败`,
    content: message,
  })
}

// 显示验证成功
const showValidationSuccess = (type: QrCodeType) => {
  if (type === 'wechat') {
    wechatValidationStatus.value = 'success'
    wechatErrorMessage.value = ''
  } else if (type === 'alipay') {
    alipayValidationStatus.value = 'success'
    alipayErrorMessage.value = ''
  }
}

const alipayChange = async (v: any) => {
  alipayFileList.value = v && v.length ? v[0].raw : alipayFileList.value
  if (!alipayFileList.value) return
  
  const file = alipayFileList.value
  
  clearUploadState('alipay')
  
  const imgValidation = await validateImage(file)
  if (!imgValidation.success) {
    showValidationError('alipay', imgValidation.errorMessage || '图片验证失败')
    return
  }
  
  const preDuplicateCheck = await checkDuplicateUpload(file, 'alipay')
  if (preDuplicateCheck.isDuplicate) {
    const duplicateTypeName = getTypeDisplayName(preDuplicateCheck.duplicateType!)
    if (preDuplicateCheck.duplicateType === 'alipay') {
      showValidationError('alipay', `您已上传过相同的支付宝收款码，无需重复上传。如需更换，请先确认新图片与原图不同。`)
    } else {
      showValidationError('alipay', `检测到这张图片与您刚才上传的【${duplicateTypeName}】是同一张图片。请确保：1. 支付宝输入框上传支付宝收款码；2. 微信输入框上传微信收款码；3. 两张码分别来自不同账号。`)
    }
    return
  }
  
  const res = await loadImg(file)
  
  if (!res) {
    showValidationError('alipay', '【支付宝收款码】无法识别二维码内容。可能原因及解决方案：1. 图片模糊不清 → 请重新截图或拍摄清晰的二维码；2. 二维码被遮挡 → 确保二维码完整可见；3. 图片有反光或阴影 → 在光线充足处重新拍摄；4. 二维码方向错误 → 确保二维码正放；5. 非收款码图片 → 请确认上传的是支付宝或微信收款码。')
    return
  }
  
  const qrContent = String(res)
  const detectedType = detectQrCodeType(qrContent)
  
  const contentDuplicateCheck = await checkDuplicateUpload(file, 'alipay', qrContent)
  if (contentDuplicateCheck.isDuplicate) {
    const duplicateTypeName = getTypeDisplayName(contentDuplicateCheck.duplicateType!)
    showValidationError('alipay', `检测到该二维码内容与已上传的【${duplicateTypeName}】重复。请确认：1. 您上传的是两个不同的收款码；2. 不是同一张图片多次上传；3. 不是相同内容的不同格式图片。`)
    return
  }
  
  if (detectedType === 'unknown') {
    const previewContent = qrContent.substring(0, 80) + (qrContent.length > 80 ? '...' : '')
    showValidationError('alipay', `【支付宝收款码】识别失败：检测到的二维码不是有效的微信或支付宝收款码。\n\n识别到的内容：${previewContent}\n\n请确认：1. 您上传的是支付宝或微信官方收款码；2. 不是普通网址二维码或其他类型二维码。`)
    return
  }
  
  if (detectedType === 'wechat') {
    showValidationError('alipay', `⚠️ 【码类型放反】检测到您在【支付宝收款码】输入框上传了【微信收款码】！\n\n正确操作：1. 当前输入框（蓝色按钮）应上传【支付宝收款码】；2. 下方输入框（绿色按钮）应上传【微信收款码】；3. 请将此图片移到下方微信输入框重新上传。`)
    return
  }
  
  await saveUploadRecord(file, 'alipay', qrContent, detectedType)
  
  alipayVal.value = qrContent
  alipayQrcodeImg.value = await drawQR(alipayVal.value, true)
  showValidationSuccess('alipay')
  showQrcode()
}

const wechatChange = async (v: any) => {
  wechatFileList.value = v && v.length ? v[0].raw : wechatFileList.value
  if (!wechatFileList.value) return
  
  const file = wechatFileList.value
  
  clearUploadState('wechat')
  
  const imgValidation = await validateImage(file)
  if (!imgValidation.success) {
    showValidationError('wechat', imgValidation.errorMessage || '图片验证失败')
    return
  }
  
  const preDuplicateCheck = await checkDuplicateUpload(file, 'wechat')
  if (preDuplicateCheck.isDuplicate) {
    const duplicateTypeName = getTypeDisplayName(preDuplicateCheck.duplicateType!)
    if (preDuplicateCheck.duplicateType === 'wechat') {
      showValidationError('wechat', `您已上传过相同的微信收款码，无需重复上传。如需更换，请先确认新图片与原图不同。`)
    } else {
      showValidationError('wechat', `检测到这张图片与您刚才上传的【${duplicateTypeName}】是同一张图片。请确保：1. 微信输入框上传微信收款码；2. 支付宝输入框上传支付宝收款码；3. 两张码分别来自不同账号。`)
    }
    return
  }
  
  const res = await loadImg(file)
  
  if (!res) {
    showValidationError('wechat', '【微信收款码】无法识别二维码内容。可能原因及解决方案：1. 图片模糊不清 → 请重新截图或拍摄清晰的二维码；2. 二维码被遮挡 → 确保二维码完整可见；3. 图片有反光或阴影 → 在光线充足处重新拍摄；4. 二维码方向错误 → 确保二维码正放；5. 非收款码图片 → 请确认上传的是微信或支付宝收款码。')
    return
  }
  
  const qrContent = String(res)
  const detectedType = detectQrCodeType(qrContent)
  
  const contentDuplicateCheck = await checkDuplicateUpload(file, 'wechat', qrContent)
  if (contentDuplicateCheck.isDuplicate) {
    const duplicateTypeName = getTypeDisplayName(contentDuplicateCheck.duplicateType!)
    showValidationError('wechat', `检测到该二维码内容与已上传的【${duplicateTypeName}】重复。请确认：1. 您上传的是两个不同的收款码；2. 不是同一张图片多次上传；3. 不是相同内容的不同格式图片。`)
    return
  }
  
  if (detectedType === 'unknown') {
    const previewContent = qrContent.substring(0, 80) + (qrContent.length > 80 ? '...' : '')
    showValidationError('wechat', `【微信收款码】识别失败：检测到的二维码不是有效的微信或支付宝收款码。\n\n识别到的内容：${previewContent}\n\n请确认：1. 您上传的是微信或支付宝官方收款码；2. 不是普通网址二维码或其他类型二维码。`)
    return
  }
  
  if (detectedType === 'alipay') {
    showValidationError('wechat', `⚠️ 【码类型放反】检测到您在【微信收款码】输入框上传了【支付宝收款码】！\n\n正确操作：1. 当前输入框（绿色按钮）应上传【微信收款码】；2. 上方输入框（蓝色按钮）应上传【支付宝收款码】；3. 请将此图片移到上方支付宝输入框重新上传。`)
    return
  }
  
  await saveUploadRecord(file, 'wechat', qrContent, detectedType)
  
  wechatVal.value = qrContent
  wechatQrcodeImg.value = await drawQR(wechatVal.value)
  showValidationSuccess('wechat')
  showQrcode()
}

// 支付宝隐藏比例
const qrHideSize = ref<number>(50)
const alipayHideChange = (v: any) => {
  qrHideSize.value = v
  alipayChange(null)
}

// 生成二维码
const showQrcode = async () => {
  if (!alipayQrcodeImg.value || !wechatQrcodeImg.value) return
}

// 加载图片
const loadImg = (file: any) => {
  if (!file) return
  const reader = new FileReader()
  reader.readAsDataURL(file)
  return new Promise((resolve) => {
    reader.onload = (e) => {
      const image = new Image()
      image.src = e.target!.result as any
      image.onload = () => {
        const code = qrcodeResult(image)
        resolve(code)
      }
    }
  })
}

//  识别二维码
const qrcodeResult = (image: any) => {
  const canvas = document.createElement('canvas')
  const context: any = canvas.getContext('2d')
  canvas.width = image.width
  canvas.height = image.height
  context.drawImage(image, 0, 0, canvas.width, canvas.height)
  const imageData = context.getImageData(0, 0, canvas.width, canvas.height)
  const decodedResult = jsQR(imageData.data, imageData.width, imageData.height, {
    inversionAttempts: 'dontInvert',
  })
  return decodedResult?.data
}

// 添加清除右上角的函数
const qrcodeDom = ref<any>()
const qrSize = ref<number>(0)
const drawQR = async (qrValue: string, hide: boolean = false) => {
  const qrDom = document.createElement('canvas')
  await QrCode.toCanvas(qrDom, qrValue, {
    errorCorrectionLevel: 'H',
    width: qrSize.value,
    margin: 0,
    color: {
      dark: '#000000',
      light: '#ffffff',
    },
  })
  if (hide) {
    const ctx: any = qrDom.getContext('2d')
    const clearWidth = (qrSize.value / 2) * (qrHideSize.value / 100)
    ctx.clearRect(qrSize.value / 2, qrSize.value - clearWidth, qrSize.value / 2, clearWidth)
  }
  return qrDom.toDataURL('image/png')
}

// 生成前二次验证
const canGenerateQrcode = computed(() => {
  if (!wechatVal.value || !alipayVal.value) {
    return { success: false, message: '请先上传微信收款码和支付宝收款码' }
  }
  
  if (wechatValidationStatus.value !== 'success') {
    return { success: false, message: '微信收款码验证失败，请重新上传' }
  }
  
  if (alipayValidationStatus.value !== 'success') {
    return { success: false, message: '支付宝收款码验证失败，请重新上传' }
  }
  
  if (String(wechatVal.value) === String(alipayVal.value)) {
    return { success: false, message: '检测到微信收款码和支付宝收款码内容相同，请确认上传了两张不同的收款码' }
  }
  
  const wechatType = detectQrCodeType(String(wechatVal.value))
  const alipayType = detectQrCodeType(String(alipayVal.value))
  
  if (wechatType !== 'wechat') {
    return { success: false, message: `微信收款码位置识别为非微信码（检测到: ${wechatType === 'alipay' ? '支付宝码' : '未知类型'}），请重新上传` }
  }
  
  if (alipayType !== 'alipay') {
    return { success: false, message: `支付宝收款码位置识别为非支付宝码（检测到: ${alipayType === 'wechat' ? '微信码' : '未知类型'}），请重新上传` }
  }
  
  return { success: true, message: '' }
})

// 下载二维码
const downloadQrcode = async () => {
  const validation = canGenerateQrcode.value
  if (!validation.success) {
    NotifyPlugin.error({
      title: '无法生成二维码',
      content: validation.message,
    })
    return
  }
  
  const canvas = await html2canvas(qrcodeDom.value, { useCORS: true })
  const dataURL = canvas.toDataURL('image/png')
  const link = document.createElement('a')
  link.href = dataURL
  link.download = 'PayQrcode.png'
  link.click()
}

onMounted(() => {
  qrSize.value = qrcodeDom.value!.clientWidth
})
</script>
<style lang="less" scoped>
@import url('./Main.less');
</style>
