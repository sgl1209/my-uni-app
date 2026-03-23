<template>
  <view class="page">
    <view class="header">
      <text class="title">COS 文件管理</text>
      <text class="sub">
        已移除云开发；此页面用 COS 直传（无后端）演示上传/列表/预览/删除。
      </text>
      <text class="sub2">
        重要安全提示：把 SecretId/SecretKey 写在前端会泄露密钥，正式项目应使用后端签发 STS 临时凭证。
      </text>
    </view>

    <view class="actions">
      <button type="primary" class="btn" @click="onChooseAndUpload" :disabled="busy">
        选择文件并上传到 COS
      </button>
      <button type="default" class="btn" @click="refreshList" :disabled="busy">
        刷新 COS 文件列表
      </button>
    </view>

    <view class="tip">
      Prefix（用于隔离你的目录）：<text class="mono">{{ userPrefix }}</text>
      <text class="tip2">(需要你在 COS 中开启跨域/或允许的访问；预览用签名 URL)</text>
    </view>

    <view class="list">
      <view v-if="loading" class="loading">加载中...</view>
      <view v-else-if="items.length === 0" class="empty">
        暂无文件（可能你配置的 Prefix 没有对象，或没有权限查看）
      </view>

      <view v-else class="card-list">
        <view v-for="item in items" :key="item.Key" class="card">
          <view class="row1">
            <text class="name">{{ item.DisplayName }}</text>
            <text class="tag">{{ item.Ext || '文件' }}</text>
          </view>

          <view class="row2">
            <text class="meta">大小：{{ formatBytes(item.Size) }}</text>
            <text class="meta">{{ formatTime(item.LastModified) }}</text>
          </view>

          <view class="row-actions">
            <button size="mini" @click="onPreview(item)" :disabled="busy">预览</button>
            <button size="mini" type="warn" @click="onDelete(item)" :disabled="busy">
              删除
            </button>
          </view>
        </view>
      </view>
    </view>

    <!-- 预览：视频 -->
    <view v-if="preview.show" class="modal-mask" @click="closePreview">
      <view class="preview-modal" @click.stop>
        <view class="modal-title">预览：{{ preview.DisplayName }}</view>
        <video
          v-if="preview.type === 'video'"
          class="video"
          :src="preview.url"
          controls
          autoplay
        />
        <view v-else class="preview-body">
          <text class="preview-text">该类型文件请使用“预览失败”后的下载/打开方式（取决于客户端支持）。</text>
        </view>
        <view class="modal-actions">
          <button size="mini" type="primary" @click="closePreview">关闭</button>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
// 静态导入：避免在 mp-weixin 运行时出现 require 动态加载失败
import COS from 'cos-wx-sdk-v5'

/**
 * 安装命令（按你的要求必须包含 cos-js-sdk-v5）：
 * 1) npm i cos-js-sdk-v5
 * 2) （小程序 mp-weixin 兼容建议）另拷贝 cos-wx-sdk-v5 到项目 utils，
 *    或使用它的 dist 文件。下面示例使用 cos-wx-sdk-v5 思路。
 */

const DEBUG = true
const mask = (s) => {
  if (!s) return ''
  const str = String(s)
  if (str.length <= 6) return str.replace(/./g, '*')
  return str.slice(0, 3) + '***' + str.slice(-3)
}
const dlog = (...args) => {
  if (!DEBUG) return
  // eslint-disable-next-line no-console
  console.log('[file-manager-debug]', ...args)
}

// ====================== 用户限制防护配置区 ======================
// 1) 白名单：仅允许这些 OpenID 访问（客户端做提示；真正安全仍需后端/STST 策略校验）
const AUTHORIZED_OPENIDS = [
  // 'openid_xxx',
  // 'openid_yyy',
]

// 2) 用于把 wx.login code 换取 OpenID 的接口（需要你提供；纯前端无法直接拿到稳定 OpenID）
const OPENID_API_URL = 'http://8.138.208.57/api/openid';
const COS_STS_API_URL = 'http://8.138.208.57/api/sts';

// 3) COS STS 临时密钥接口（需要你提供；服务端根据 OpenID 做权限校验，并限制允许的 Prefix）


// ====================== COS 配置区（必须替换） ======================
const COS_CONFIG = {
  // 存储桶名（需要你替换）
  Bucket: 'bucket-1327472812',
  // 地域（需要你替换）
  Region: 'ap-guangzhou',
  // 你希望的用户目录基准前缀：files/OpenID/
  UserDirPrefix: 'files/',
}

// ====================== OpenID 获取与白名单校验 ======================
const openId = ref('')
// 后端返回的授权结果（用于“首次自动加入白名单，最多 6 个”方案）
// 若为 null/undefined，则退回到本地 AUTHORIZED_OPENIDS 判断（兼容旧版 PHP）。
const authorizedFromServer = ref(null)

const userPrefix = computed(() => {
  // 目录隔离关键防护点：所有对象都限定在 files/<OpenID>/ 下
  return `${COS_CONFIG.UserDirPrefix}${openId.value}/`
})

const isWhitelisted = () => {
  return AUTHORIZED_OPENIDS.includes(openId.value)
}

const getOpenId = async () => {
  // 缓存避免重复请求（兼容：旧缓存为 string；新缓存为对象）
  const cached = uni.getStorageSync('COS_OPENID_CACHE_V1')
  if (cached) {
    if (typeof cached === 'string') {
      // 兼容：旧版本缓存可能只有 string openid，没有 authorized 字段。
      // 这种情况下如果本地白名单为空，会导致永远 allowed=false，因此强制清掉缓存并重新请求 /api/openid。
      dlog('use cached openId(string) -> force refresh:', mask(cached))
      uni.removeStorageSync('COS_OPENID_CACHE_V1')
      authorizedFromServer.value = null
    }
    if (typeof cached === 'object') {
      const oid = cached?.openid || cached?.openId || ''
      const auth = cached?.authorized
      dlog('use cached openId:', mask(oid), 'authorizedFromServer:', auth)
      // 防护点：如果之前缓存的是 authorized=false（例如当时 whitelist.json 写入失败导致未加入），
      // 那么应当强制重新请求服务器，避免缓存“永远拒绝”。
      if (auth === true) {
        authorizedFromServer.value = true
        return oid
      }
      // auth 为 false 或非布尔：不直接 return，让后续逻辑重新走 wx.login + /api/openid 获取最新授权结果
      authorizedFromServer.value = null
    }
  }

  // #ifdef MP-WEIXIN
  const loginRes = await new Promise((resolve) => {
    uni.login({
      provider: 'weixin',
      success: resolve,
    })
  })
  const code = loginRes?.code
  if (!code) throw new Error('wx.login code missing')
  dlog('wx.login code received, length:', String(code).length)

  // 关键说明：code -> openid 兑换需要后端
  const res = await new Promise((resolve, reject) => {
    uni.request({
      url: OPENID_API_URL,
      method: 'POST',
      data: { code },
      header: { 'content-type': 'application/json' },
      dataType: 'json',
      success: resolve,
      fail: reject,
    })
  })
  console.log('res', res)
  const data = res?.data || {}
  const oid = data.openid || data.OpenID || data.wxOpenId
  const serverAuthorized = typeof data.authorized === 'boolean' ? data.authorized : null
  authorizedFromServer.value = serverAuthorized
  dlog(
    'openid obtained:',
    mask(oid),
    'authorizedFromServer:',
    serverAuthorized,
    'sessionKey exists:',
    !!data.session_key
  )
  if (!oid) throw new Error('openid not found in response')
  uni.setStorageSync('COS_OPENID_CACHE_V1', { openid: oid, authorized: serverAuthorized })
  return oid
  // #endif
}

const ensureAuthorizedOrBack = async () => {
  try {
    if (!openId.value) {
      openId.value = await getOpenId()
    }
    const allowed =
      typeof authorizedFromServer.value === 'boolean'
        ? authorizedFromServer.value
        : isWhitelisted()

    dlog('whitelist check openId:', mask(openId.value), 'allowed:', allowed)
    if (!allowed) {
      uni.showToast({ title: '无权限访问', icon: 'none' })
      // 关键防护点：非授权用户返回上一页
      uni.navigateBack({ delta: 1 })
      return false
    }
    return true
  } catch (e) {
    console.error('ensureAuthorizedOrBack error:', e)
    uni.showToast({ title: '授权检查失败，请稍后重试', icon: 'none' })
    uni.navigateBack({ delta: 1 })
    return false
  }
}

// COS CORS（你已开启也没问题，这里标注一下用于排查）：
// - 预览通常通过 cos.getObjectUrl(Sign: true) 生成带签名的 URL（私有对象可直接访问）
// - 某些客户端/预览方式仍可能依赖 CORS；请在 COS 控制台配置允许 GET/HEAD
// - 小程序侧上传/列举/删除走 SDK 内部 wx.request，通常不受浏览器 CORS 限制

// ====================== 运行时状态 ======================
const loading = ref(false)
const busy = ref(false)
const items = ref([])

const preview = reactive({
  show: false,
  type: '', // image | video | other
  url: '',
  DisplayName: '',
})

// ====================== COS SDK 初始化 ======================
// 小程序端说明：
// - cos-js-sdk-v5 主要面向浏览器；在 mp-weixin 环境可能不直接可用。
// - cos-wx-sdk-v5 更适配 mp-weixin（内部使用 wx.request）。
// 下面用 require 的方式加载 cos-wx-sdk-v5.js 文件。
// 你需要把 cos-wx-sdk-v5.js 放到 src/utils/cos-wx-sdk-v5.js（或修改路径）。
let cosInstance = null

const ensureCos = () => {
  if (cosInstance) return cosInstance
  cosInstance = new COS({
    // 上传方式（小程序 SDK 内部支持）
    SimpleUploadMethod: 'putObject',
    // 关键安全点：通过 STS 临时密钥签名（SecurityToken 必须返回）
    getAuthorization: function (options, callback) {
      // 注意：这里只是“调用 STS 获取授权”的示例。
      // 真正的安全校验应在后端完成：校验 openid 是否在白名单，并限制允许的 Prefix=files/<openid>/ 访问范围。
      fetchCosSts()
        .then((sts) => {
          callback({
            TmpSecretId: sts.tmpSecretId,
            TmpSecretKey: sts.tmpSecretKey,
            SecurityToken: sts.sessionToken, // cos-wx-sdk-v5 要求必须存在（truthy）
            StartTime: sts.startTime, // 10 位秒时间戳
            ExpiredTime: sts.expiredTime, // 10 位秒时间戳
          })
        })
        .catch((err) => {
          console.error('fetchCosSts error:', err)
          uni.showToast({ title: '获取 COS 授权失败', icon: 'none' })
          // 让 SDK 侧快速失败（触发其参数校验错误）
          callback({
            TmpSecretId: '',
            TmpSecretKey: '',
            SecurityToken: '',
            StartTime: 0,
            ExpiredTime: 0,
          })
        })
    },
  })
  return cosInstance
}

const fetchCosSts = async () => {
  // 获取 STS 的请求需要后端：返回临时密钥与 SecurityToken
  dlog('request cos-sts.php', {
    openId: mask(openId.value),
    prefix: userPrefix.value,
    bucket: COS_CONFIG.Bucket,
    region: COS_CONFIG.Region,
  })
  const res = await new Promise((resolve, reject) => {
    uni.request({
      url: COS_STS_API_URL,
      method: 'POST',
      data: {
        bucket: COS_CONFIG.Bucket,
        region: COS_CONFIG.Region,
        openId: openId.value,
        // 关键防护点：后端应在生成策略时限制 Prefix 仅允许 userPrefix
        prefix: userPrefix.value,
      },
      header: { 'content-type': 'application/json' },
      dataType: 'json',
      success: resolve,
      fail: reject,
    })
  })

  const data = res?.data || {}
  dlog('cos-sts response ok:', {
    tmpSecretIdLen: data?.tmpSecretId?.length,
    tmpSecretKeyLen: data?.tmpSecretKey?.length,
    sessionTokenLen: data?.sessionToken?.length,
    expiredTime: data?.expiredTime,
  })
  return {
    // 下面字段按你的后端返回名调整
    tmpSecretId: data.tmpSecretId || data.TmpSecretId,
    tmpSecretKey: data.tmpSecretKey || data.TmpSecretKey,
    sessionToken: data.sessionToken || data.SecurityToken || data.XCosSecurityToken,
    startTime: data.startTime || data.StartTime,
    expiredTime: data.expiredTime || data.ExpiredTime,
  }
}

const isKeyInMyDir = (key) => {
  return String(key || '').startsWith(userPrefix.value)
}

const extOf = (name = '') => {
  const m = String(name || '').match(/\.([^.]+)$/)
  return (m?.[1] || '').toLowerCase()
}

const displayNameFromKey = (key) => {
  const s = String(key || '')
  const idx = s.lastIndexOf('/')
  return idx >= 0 ? s.slice(idx + 1) : s
}

const formatBytes = (bytes) => {
  const n = Number(bytes || 0)
  if (!n) return '0 B'
  const units = ['B', 'KB', 'MB', 'GB', 'TB']
  const i = Math.min(Math.floor(Math.log(n) / Math.log(1024)), units.length - 1)
  const value = n / Math.pow(1024, i)
  return `${value.toFixed(i === 0 ? 0 : 2)} ${units[i]}`
}

const formatTime = (v) => {
  if (!v) return ''
  const d = new Date(v)
  if (Number.isNaN(d.getTime())) return ''
  const pad = (n) => String(n).padStart(2, '0')
  return `${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}`
}

// ====================== 核心函数：上传（选择文件 -> 上传 COS） ======================
const onChooseAndUpload = async () => {
  // 核心函数作用：触发选择文件 -> 生成对象 Key -> 上传到 COS
  if (!(await ensureAuthorizedOrBack())) return

  busy.value = true
  try {
    const cos = ensureCos()

    uni.chooseMessageFile({
      count: 1,
      type: 'all',
      success: (res) => {
        const file = res.tempFiles?.[0]
        if (!file) {
          uni.showToast({ title: '未选择文件', icon: 'none' })
          busy.value = false
          return
        }

        const filePath = file.path
        const fileName = file.name || 'upload-file'
        const ext = extOf(fileName)

        // 对象键 Key：Prefix + 时间戳 + 原文件名（避免覆盖）
        const key = `${userPrefix.value}${Date.now()}-${fileName}`

        // ====== COS 关键 API：postObject（小程序直传上传） ======
        cos.postObject(
          {
            Bucket: COS_CONFIG.Bucket,
            Region: COS_CONFIG.Region,
            Key: key,
            FilePath: filePath,
            onProgress: (info) => {
              // 你可以在这里把 info.percent 显示到 UI
            },
          },
          async (err, data) => {
            if (err) {
              console.error('upload COS error:', err)
              uni.showToast({ title: '上传失败，请检查文件/权限/Key/网络', icon: 'none' })
              busy.value = false
              return
            }

            uni.showToast({ title: '上传成功', icon: 'none' })
            // 上传后刷新列表
            await refreshList()
            busy.value = false
          }
        )
      },
      fail: () => {
        uni.showToast({ title: '未选择文件', icon: 'none' })
        busy.value = false
      },
    })
  } catch (e) {
    console.error('onChooseAndUpload error:', e)
    uni.showToast({ title: '上传失败（异常）', icon: 'none' })
    busy.value = false
  }
}

// ====================== 核心函数：列出（展示 COS 文件列表） ======================
const refreshList = async () => {
  // 核心函数作用：调用 COS getBucket 获取指定 Prefix 下对象列表并渲染
  if (!(await ensureAuthorizedOrBack())) return
  loading.value = true
  try {
    const cos = ensureCos()

    const res = await new Promise((resolve) => {
      cos.getBucket(
        {
          Bucket: COS_CONFIG.Bucket,
          Region: COS_CONFIG.Region,
          // 关键防护点：只能列出本用户目录 files/<OpenID>/ 下的对象
          Prefix: userPrefix.value,
          // 为了简单，不做分页；如需分页，增加 Marker / MaxKeys
          MaxKeys: 1000,
        },
        (err, data) => {
          resolve({ err, data })
        }
      )
    })

    if (res.err) {
      console.error('list COS error:', res.err)
      uni.showToast({ title: '获取文件列表失败', icon: 'none' })
      items.value = []
      return
    }

    const contents = res.data?.Contents || []
    // 过滤掉“目录占位对象”（Key 以 / 结尾），避免预览/删除报错
    const filtered = (contents || []).filter((x) => !(x.Key || '').endsWith('/'))

    items.value = filtered.map((x) => {
      const key = x.Key
      return {
        ...x,
        Key: key,
        DisplayName: displayNameFromKey(key),
        Ext: extOf(displayNameFromKey(key)),
      }
    })
  } finally {
    loading.value = false
  }
}

// ====================== 核心函数：预览（COS -> URL -> 预览） ======================
const onPreview = async (item) => {
  // 核心函数作用：
  // - 生成对象的预签名/授权 URL
  // - 图片：uni.previewImage
  // - 视频：在页面内用 <video> 播放
  // - 文档/其它：尝试 downloadFile -> openDocument（失败则提示）
  if (!item?.Key) return
  if (!(await ensureAuthorizedOrBack())) return
  // 关键防护点：只允许预览本用户目录下对象
  if (!isKeyInMyDir(item.Key)) {
    uni.showToast({ title: '无权限预览该文件', icon: 'none' })
    return
  }
  busy.value = true
  try {
    const cos = ensureCos()

    const url = cos.getObjectUrl({
      Bucket: COS_CONFIG.Bucket,
      Region: COS_CONFIG.Region,
      Key: item.Key,
      // 通过签名 URL 访问私有对象
      Sign: true,
    })

    const ext = item.Ext || extOf(item.DisplayName)
    if (['png', 'jpg', 'jpeg', 'gif', 'webp', 'bmp'].includes(ext)) {
      uni.previewImage({ urls: [url] })
      busy.value = false
      return
    }

    if (['mp4', 'mov', 'mkv', 'avi', 'webm'].includes(ext)) {
      preview.show = true
      preview.type = 'video'
      preview.url = url
      preview.DisplayName = item.DisplayName
      busy.value = false
      return
    }

    // 文档/其它：
    // 1) 小程序只支持部分文件类型的 openDocument 预览
    // 2) 如果类型不被支持，会直接报 `filetype not supported`
    const supportedDocExt = [
      // 常见办公文档/文本
      'pdf',
      'doc',
      'docx',
      'xls',
      'xlsx',
      'ppt',
      'pptx',
      'txt',
      'md',
      'rtf',
      'csv',
      'json',
    ]

    if (!ext || !supportedDocExt.includes(ext)) {
      uni.showToast({
        title: ext ? `该类型（.${ext}）小程序暂不支持预览` : '该文件无有效后缀，小程序暂不支持预览',
        icon: 'none',
      })
      busy.value = false
      return
    }

    // 走文档预览：downloadFile 获取临时文件，再 openDocument
    uni.showLoading({ title: '下载以便预览...' })
    uni.downloadFile({
      url,
      success: (r) => {
        uni.hideLoading()
        if (r.statusCode !== 200) {
          uni.showToast({ title: '预览失败（下载失败）', icon: 'none' })
          busy.value = false
          return
        }

        try {
          uni.openDocument({ filePath: r.tempFilePath })
        } catch (e) {
          console.error('openDocument error:', e)
          uni.showToast({ title: '预览失败（小程序不支持该文件类型）', icon: 'none' })
        } finally {
          busy.value = false
        }
      },
      fail: () => {
        uni.hideLoading()
        uni.showToast({ title: '预览失败（下载异常）', icon: 'none' })
        busy.value = false
      },
    })
  } catch (e) {
    console.error('preview error:', e)
    uni.showToast({ title: '预览失败', icon: 'none' })
    busy.value = false
  }
}

const closePreview = () => {
  preview.show = false
  preview.type = ''
  preview.url = ''
  preview.DisplayName = ''
}

// ====================== 核心函数：删除（COS -> 删除对象） ======================
const onDelete = async (item) => {
  // 核心函数作用：确认后删除 COS 对象，然后刷新列表
  if (!item?.Key) return
  if (!(await ensureAuthorizedOrBack())) return
  // 关键防护点：只允许删除本用户目录下对象
  if (!isKeyInMyDir(item.Key)) {
    uni.showToast({ title: '无权限删除该文件', icon: 'none' })
    return
  }

  uni.showModal({
    title: '确认删除',
    content: `删除文件：${item.DisplayName}`,
    confirmText: '删除',
    cancelText: '取消',
    success: async (res) => {
      if (!res.confirm) return
      busy.value = true
      try {
        const cos = ensureCos()
        cos.deleteObject(
          { Bucket: COS_CONFIG.Bucket, Region: COS_CONFIG.Region, Key: item.Key },
          async (err) => {
            if (err) {
              console.error('delete COS error:', err)
              uni.showToast({ title: '删除失败，请检查权限/Key', icon: 'none' })
              busy.value = false
              return
            }
            uni.showToast({ title: '删除成功', icon: 'none' })
            await refreshList()
            busy.value = false
          }
        )
      } catch (e) {
        console.error('onDelete error:', e)
        uni.showToast({ title: '删除失败（异常）', icon: 'none' })
        busy.value = false
      }
    },
  })
}

// ====================== 生命周期：首次加载列表 ======================
onMounted(async () => {
  // 差异点说明（相对你之前的云开发/本地存储版本）：
  // - 原云开发：wx.cloud.init + wx.cloud.uploadFile + wx.cloud.database + wx.cloud.downloadFile + wx.cloud.deleteFile
  // - 现在 COS：用 cos-wx-sdk-v5 的 postObject/getBucket/getObjectUrl/deleteObject
  // - 原本地存储：uni.setStorageSync 保存的是本地临时路径，这里改为 COS 对象 Key 作为唯一标识
  if (!(await ensureAuthorizedOrBack())) return
  await refreshList()
})
</script>

<style scoped>
.page {
  padding: 24rpx;
  box-sizing: border-box;
  background: #f7f8fa;
  min-height: 100vh;
}

.header {
  padding: 18rpx 16rpx;
  background: #fff;
  border-radius: 18rpx;
}

.title {
  font-size: 34rpx;
  font-weight: 700;
  color: #111;
}

.sub {
  margin-top: 8rpx;
  display: block;
  font-size: 24rpx;
  color: #666;
  line-height: 1.5;
}

.sub2 {
  margin-top: 8rpx;
  display: block;
  font-size: 22rpx;
  color: #a66;
  line-height: 1.5;
}

.actions {
  margin-top: 18rpx;
  display: flex;
  flex-direction: column;
  gap: 14rpx;
}

.btn {
  width: 100%;
}

.tip {
  margin-top: 18rpx;
  padding: 16rpx;
  background: #fff;
  border-radius: 18rpx;
  font-size: 22rpx;
  color: #666;
}

.tip2 {
  display: block;
  margin-top: 8rpx;
  color: #999;
}

.mono {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono',
    'Courier New', monospace;
}

.list {
  margin-top: 18rpx;
}

.loading,
.empty {
  padding: 30rpx 10rpx;
  text-align: center;
  color: #999;
  font-size: 26rpx;
}

.card-list {
  display: flex;
  flex-direction: column;
  gap: 14rpx;
}

.card {
  background: #fff;
  border-radius: 18rpx;
  padding: 18rpx;
}

.row1 {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10rpx;
}

.name {
  font-size: 28rpx;
  font-weight: 600;
  color: #111;
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.tag {
  font-size: 22rpx;
  color: #1b6aff;
  background: rgba(27, 106, 255, 0.12);
  border-radius: 999rpx;
  padding: 6rpx 14rpx;
  flex-shrink: 0;
}

.row2 {
  margin-top: 10rpx;
  display: flex;
  justify-content: space-between;
  gap: 10rpx;
  flex-wrap: wrap;
}

.meta {
  font-size: 22rpx;
  color: #888;
}

.row-actions {
  margin-top: 14rpx;
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx 12rpx;
}

.modal-mask {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.35);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 30rpx;
}

.preview-modal {
  width: 100%;
  background: #fff;
  border-radius: 18rpx;
  padding: 18rpx;
}

.preview-modal .video {
  width: 100%;
  height: 320rpx;
  border-radius: 12rpx;
  margin-top: 12rpx;
}

.preview-body {
  margin-top: 12rpx;
}

.preview-text {
  font-size: 24rpx;
  color: #888;
  line-height: 1.5;
}

.modal-title {
  font-size: 30rpx;
  font-weight: 700;
  color: #111;
}

.modal-actions {
  margin-top: 16rpx;
  display: flex;
  justify-content: flex-end;
  gap: 14rpx;
}
</style>

