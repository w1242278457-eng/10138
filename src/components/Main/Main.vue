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

//  是否美化
const themeStatus = ref<string>('none')

//  上传支付宝收款码
const alipayFileList = ref<any>()
const alipayVal = ref<any>()
const alipayQrcodeImg = ref<string>()
const alipayValidationStatus = ref<'none' | 'success' | 'error'>('none')
const alipayErrorMessage = ref<string>('')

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

// 图片预验证
const validateImage = async (file: File, expectedType: QrCodeType): Promise<ImageValidationResult> => {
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
    return { success: false, errorMessage: '不支持的图片格式，请上传 jpg/png/gif/bmp/webp 格式的图片' }
  }

  if (file.size > MAX_FILE_SIZE) {
    return { success: false, errorMessage: `图片文件过大（${(file.size / 1024 / 1024).toFixed(2)}MB），请选择小于 5MB 的图片` }
  }

  return new Promise((resolve) => {
    const image = new Image()
    image.onload = () => {
      if (image.width < MIN_IMAGE_DIMENSION || image.height < MIN_IMAGE_DIMENSION) {
        resolve({ success: false, errorMessage: `图片尺寸过小（${image.width}x${image.height}），请上传尺寸不小于 ${MIN_IMAGE_DIMENSION}x${MIN_IMAGE_DIMENSION} 的图片` })
        return
      }

      if (image.width > MAX_IMAGE_DIMENSION || image.height > MAX_IMAGE_DIMENSION) {
        resolve({ success: false, errorMessage: `图片尺寸过大（${image.width}x${image.height}），请上传尺寸不超过 ${MAX_IMAGE_DIMENSION}x${MAX_IMAGE_DIMENSION} 的图片` })
        return
      }

      if (hasTransparentBackground(image)) {
        resolve({ success: false, errorMessage: '检测到图片带有透明背景，透明背景可能导致二维码识别不稳定，请使用白色背景的图片重新上传' })
        return
      }

      resolve({ success: true })
    }
    image.onerror = () => {
      resolve({ success: false, errorMessage: '图片加载失败，请确认文件是有效的图片格式' })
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

// 存储已上传文件的哈希值
const alipayFileHash = ref<string>('')
const wechatFileHash = ref<string>('')

// 检测是否重复上传
const checkDuplicateUpload = async (file: File, currentType: QrCodeType): Promise<{ isDuplicate: boolean; duplicateType: QrCodeType | null }> => {
  const fileHash = await getFileHash(file)
  
  if (currentType === 'wechat' && wechatFileHash.value === fileHash) {
    return { isDuplicate: true, duplicateType: 'wechat' }
  }
  
  if (currentType === 'alipay' && alipayFileHash.value === fileHash) {
    return { isDuplicate: true, duplicateType: 'alipay' }
  }
  
  if (currentType === 'wechat' && alipayFileHash.value === fileHash) {
    return { isDuplicate: true, duplicateType: 'alipay' }
  }
  
  if (currentType === 'alipay' && wechatFileHash.value === fileHash) {
    return { isDuplicate: true, duplicateType: 'wechat' }
  }
  
  return { isDuplicate: false, duplicateType: null }
}

// 存储文件哈希
const saveFileHash = async (file: File, type: QrCodeType) => {
  const hash = await getFileHash(file)
  if (type === 'wechat') {
    wechatFileHash.value = hash
  } else if (type === 'alipay') {
    alipayFileHash.value = hash
  }
}

// 清除验证状态
const clearValidation = (type: QrCodeType) => {
  if (type === 'wechat') {
    wechatValidationStatus.value = 'none'
    wechatErrorMessage.value = ''
    wechatFileHash.value = ''
  } else if (type === 'alipay') {
    alipayValidationStatus.value = 'none'
    alipayErrorMessage.value = ''
    alipayFileHash.value = ''
  }
}

// 显示验证错误
const showValidationError = (type: QrCodeType, message: string) => {
  if (type === 'wechat') {
    wechatValidationStatus.value = 'error'
    wechatErrorMessage.value = message
  } else if (type === 'alipay') {
    alipayValidationStatus.value = 'error'
    alipayErrorMessage.value = message
  }
  NotifyPlugin.error({
    title: '验证失败',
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
  
  clearValidation('alipay')
  
  const imgValidation = await validateImage(file, 'alipay')
  if (!imgValidation.success) {
    showValidationError('alipay', imgValidation.errorMessage || '图片验证失败')
    return
  }
  
  const duplicateCheck = await checkDuplicateUpload(file, 'alipay')
  if (duplicateCheck.isDuplicate && duplicateCheck.duplicateType === 'alipay') {
    showValidationError('alipay', '您已上传过相同的支付宝收款码，无需重复上传')
    return
  }
  if (duplicateCheck.isDuplicate && duplicateCheck.duplicateType === 'wechat') {
    showValidationError('alipay', '这张图片与您刚才上传的微信收款码是同一张图片，请上传正确的支付宝收款码')
    return
  }
  
  const res = await loadImg(file)
  
  if (!res) {
    showValidationError('alipay', '无法识别二维码内容，请确保：1. 图片清晰无模糊；2. 二维码完整无遮挡；3. 图片无反光或阴影；4. 二维码方向正确')
    return
  }
  
  const detectedType = detectQrCodeType(String(res))
  
  if (detectedType === 'unknown') {
    showValidationError('alipay', `识别的二维码不是有效的收款码。识别内容：${String(res).substring(0, 50)}${String(res).length > 50 ? '...' : ''}。请上传微信或支付宝的收款码。`)
    return
  }
  
  if (detectedType === 'wechat') {
    showValidationError('alipay', `检测到您上传的是【微信收款码】，请点击"请上传微信收款码"输入框重新上传，或点击当前输入框切换为支付宝收款码。`)
    return
  }
  
  await saveFileHash(file, 'alipay')
  
  alipayVal.value = String(res)
  alipayQrcodeImg.value = await drawQR(alipayVal.value, true)
  showValidationSuccess('alipay')
  showQrcode()
}

const wechatChange = async (v: any) => {
  wechatFileList.value = v && v.length ? v[0].raw : wechatFileList.value
  if (!wechatFileList.value) return
  
  const file = wechatFileList.value
  
  clearValidation('wechat')
  
  const imgValidation = await validateImage(file, 'wechat')
  if (!imgValidation.success) {
    showValidationError('wechat', imgValidation.errorMessage || '图片验证失败')
    return
  }
  
  const duplicateCheck = await checkDuplicateUpload(file, 'wechat')
  if (duplicateCheck.isDuplicate && duplicateCheck.duplicateType === 'wechat') {
    showValidationError('wechat', '您已上传过相同的微信收款码，无需重复上传')
    return
  }
  if (duplicateCheck.isDuplicate && duplicateCheck.duplicateType === 'alipay') {
    showValidationError('wechat', '这张图片与您刚才上传的支付宝收款码是同一张图片，请上传正确的微信收款码')
    return
  }
  
  const res = await loadImg(file)
  
  if (!res) {
    showValidationError('wechat', '无法识别二维码内容，请确保：1. 图片清晰无模糊；2. 二维码完整无遮挡；3. 图片无反光或阴影；4. 二维码方向正确')
    return
  }
  
  const detectedType = detectQrCodeType(String(res))
  
  if (detectedType === 'unknown') {
    showValidationError('wechat', `识别的二维码不是有效的收款码。识别内容：${String(res).substring(0, 50)}${String(res).length > 50 ? '...' : ''}。请上传微信或支付宝的收款码。`)
    return
  }
  
  if (detectedType === 'alipay') {
    showValidationError('wechat', `检测到您上传的是【支付宝收款码】，请点击"请上传支付宝收款码"输入框重新上传，或点击当前输入框切换为微信收款码。`)
    return
  }
  
  await saveFileHash(file, 'wechat')
  
  wechatVal.value = String(res)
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
