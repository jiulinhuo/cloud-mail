<template>
  <main id="login-box" class="cm-page">
    <div class="cm-sky" aria-hidden="true">
      <canvas ref="lake" class="cm-landscape"></canvas>
      <div class="cm-mist"></div>
      <div class="cm-shoot"></div>
      <div class="cm-shoot cm-second"></div>
      <i v-for="n in 36" :key="n" class="cm-star" :style="starStyle(n)"></i>
    </div>
    <div class="cm-wait" v-if="oauthLoading" role="status"><Loading /></div>
    <section class="cm-card" :aria-busy="busy">
      <header class="cm-header">
        <h1><span class="cm-logo" aria-hidden="true"><i></i></span>CMail</h1>
        <p>{{ isLogin ? $t('loginTitle') : $t('regTitle') }}</p>
      </header>
      <form class="cm-form" @submit.prevent="isLogin ? submit() : submitRegister()">
        <el-input v-model="activeForm.email" class="cm-account" name="username" autocomplete="username"
                  :aria-label="$t('emailAccount')" :placeholder="$t('emailAccount')"
                  autocapitalize="none" :spellcheck="false" :disabled="busy"
                  @blur="cleanAccount(activeForm)" @input="stripSuffix(activeForm)">
          <template #append><span class="cm-domain">{{ suffix }}</span></template>
        </el-input>
        <el-input v-model="activeForm.password" name="password" type="password" show-password
                  :aria-label="$t('password')" :placeholder="$t('password')"
                  :autocomplete="isLogin ? 'current-password' : 'new-password'" :disabled="busy"/>
        <template v-if="!isLogin">
          <el-input v-model="registerForm.confirmPassword" name="confirmPassword" type="password" show-password
                    :aria-label="$t('confirmPwd')" :placeholder="$t('confirmPwd')" autocomplete="new-password" :disabled="busy"/>
          <el-input v-if="needsCode" v-model="registerForm.code" :placeholder="codeHint"
                    :aria-label="codeHint" autocomplete="off" :disabled="busy"/>
        </template>
        <div :id="isLogin ? 'login-turnstile' : 'register-turnstile'" v-if="verifyShow" class="cm-verify">
          <div v-if="isLogin" ref="loginTurnstileContainer" :key="'l'+turnstileContainerKey"></div>
          <div v-else ref="registerTurnstileContainer" :key="'r'+turnstileContainerKey"></div>
          <span v-if="botJsError" role="alert">{{ $t('verifyModuleFailed', {action: actionLabel}) }}</span>
        </div>
        <el-button class="cm-submit" type="primary" native-type="submit" :loading="busy">
          {{ actionLabel }}
        </el-button>
      </form>
      <div v-if="oauthProviders.length" class="cm-providers">
        <el-button v-for="p in oauthProviders" :key="p.key" :disabled="busy" @click="oauthLogin(p.key)">
          <el-avatar v-if="p.iconType === 'image'" :src="p.icon" :size="18"/>
          <Icon v-else :icon="p.icon" width="18" height="18"/>
          {{ p.label }}
        </el-button>
      </div>
      <div v-if="settingStore.settings.register === 0 || !isLogin" class="cm-switch">
        {{ isLogin ? $t('noAccount').replace(/\?$/, '？') : $t('hasAccount') }}
        <button type="button" :disabled="busy" @click="show = isLogin ? 'register' : 'login'">
          {{ isLogin ? $t('regSwitch') : $t('loginSwitch') }}
        </button>
      </div>
    </section>
    <el-dialog v-model="showBindForm" title="注册邮箱" width="min(92vw, 440px)" :close-on-click-modal="false">
      <form class="cm-form" @submit.prevent="bind">
        <el-input class="cm-account" v-model="bindForm.email" :aria-label="$t('emailAccount')"
                  :placeholder="$t('emailAccount')" autocomplete="off" :disabled="bindLoading"
                  @blur="cleanAccount(bindForm)" @input="stripSuffix(bindForm)">
          <template #append><span class="cm-domain">{{ suffix }}</span></template>
        </el-input>
        <el-input v-if="needsCode" v-model="bindForm.code" :placeholder="codeHint" :aria-label="codeHint"
                  autocomplete="off" :disabled="bindLoading"/>
        <el-button class="cm-submit" type="primary" native-type="submit" :loading="bindLoading">绑定</el-button>
      </form>
    </el-dialog>
  </main>
</template>

<script setup>
// Based on maillab/cloud-mail v3.6.1, src/views/login/index.vue.
// CMail: single-domain login, registration and account binding.
import router from '@/router'
import { useRoute } from 'vue-router'
import { computed, nextTick, onMounted, onBeforeUnmount, reactive, ref, watch } from 'vue'
import { login, register } from '@/request/login.js'
import { websiteConfig } from '@/request/setting.js'
import { isEmail } from '@/utils/verify-utils.js'
import { useSettingStore } from '@/store/setting.js'
import { useAccountStore } from '@/store/account.js'
import { useUserStore } from '@/store/user.js'
import { useUiStore } from '@/store/ui.js'
import { Icon } from '@iconify/vue'
import { loginUserInfo } from '@/request/my.js'
import { permsToRouter } from '@/perm/perm.js'
import { useI18n } from 'vue-i18n'
import { oauthBindUser, oauthLinuxDoLogin, oauthGithubLogin, oauthGoogleLogin } from '@/request/ouath.js'
import { reloadTurnstileScript } from '@/utils/turnstile-script.js'
import Loading from '@/components/loading/index.vue'
import { ElMessage } from 'element-plus'

const { t } = useI18n()
const accountStore = useAccountStore()
const userStore = useUserStore()
const uiStore = useUiStore()
const settingStore = useSettingStore()
const route = useRoute()
const suffix = '@20060706.xyz'
const show = ref('login')
const isLogin = computed(() => show.value === 'login')
const loginLoading = ref(false)
const registerLoading = ref(false)
const oauthLoading = ref(false)
const bindLoading = ref(false)
const busy = computed(() => loginLoading.value || registerLoading.value || oauthLoading.value || bindLoading.value)
const showBindForm = ref(false)
const bindForm = reactive({ email: '', oauthUserId: '', code: '' })
const form = reactive({ email: '', password: '' })
const registerForm = reactive({ email: '', password: '', confirmPassword: '', code: null })
const activeForm = computed(() => isLogin.value ? form : registerForm)
const actionLabel = computed(() => t(isLogin.value ? 'loginBtn' : 'regBtn'))
const needsCode = computed(() => [0, 2].includes(settingStore.settings.regKey))
const codeHint = computed(() => t(settingStore.settings.regKey === 0 ? 'regKey' : 'regKeyOptional'))

function cleanAccount(fields) {
  const account = fields.email.trim()
  fields.email = account.toLowerCase().endsWith(suffix) ? account.slice(0, -suffix.length) : account
}
function stripSuffix(fields) {
  if (fields.email.trim().toLowerCase().endsWith(suffix)) cleanAccount(fields)
}
function notify(key, params) {
  ElMessage({ message: t(key, params), type: "error", plain: true })
  return null
}
function getEmail(fields, checkPrefix = false) {
  cleanAccount(fields)
  const name = fields.email
  if (!name) return notify('emptyEmailMsg')
  if (name.includes('@') || !isEmail(name + suffix)) return notify('notEmailMsg')
  const min = settingStore.settings.minEmailPrefix
  if (checkPrefix && name.length < min) return notify('minEmailPrefix', { msg: min })
  if (checkPrefix && settingStore.settings.regKey === 0 && !fields.code) return notify('emptyRegKeyMsg')
  return name + suffix
}

const verifyShow = ref(false)
const botJsError = ref(false)
const loginTurnstileContainer = ref(null)
const registerTurnstileContainer = ref(null)
const turnstileContainerKey = ref(0)
const turnstileContainer = computed(() => isLogin.value ? loginTurnstileContainer.value : registerTurnstileContainer.value)
let verifyToken = ''
let turnstileId = null
let turnstileLoading = false
let verifyGeneration = 0

function clearTurnstile() {
  verifyGeneration++
  if (turnstileId !== null) window.turnstile?.remove(turnstileId)
  turnstileId = null
  verifyShow.value = false
  botJsError.value = false
  verifyToken = ''
  turnstileLoading = false
}
watch(show, clearTurnstile)
onBeforeUnmount(clearTurnstile)

function renderTurnstile(api, container) {
  turnstileId = api.render(container, {
    sitekey: settingStore.settings.siteKey,
    size: 'flexible',
    callback: token => {
      if (turnstileContainer.value !== container) return
      verifyToken = token
      botJsError.value = false
    },
    'expired-callback': () => {
      if (turnstileContainer.value === container) verifyToken = ''
    },
    'error-callback': () => {
      if (turnstileContainer.value !== container) return true
      verifyToken = ''
      botJsError.value = true
      return true
    }
  })
}

async function showTurnstile() {
  if (turnstileLoading) return
  const generation = ++verifyGeneration
  verifyToken = ''
  botJsError.value = false
  verifyShow.value = true
  turnstileLoading = true
  await nextTick()
  let container = turnstileContainer.value
  try {
    if (generation !== verifyGeneration || !container) return
    if (turnstileId !== null) window.turnstile.reset(turnstileId)
    else renderTurnstile(window.turnstile, container)
  } catch {
    if (generation !== verifyGeneration || turnstileContainer.value !== container) return
    turnstileId = null
    turnstileContainerKey.value++
    await nextTick()
    container = turnstileContainer.value
    try {
      if (!container || generation !== verifyGeneration) return
      const api = await reloadTurnstileScript()
      if (generation === verifyGeneration && turnstileContainer.value === container) renderTurnstile(api, container)
    } catch {
      if (generation === verifyGeneration && turnstileContainer.value === container) botJsError.value = true
    }
  } finally {
    if (generation === verifyGeneration) turnstileLoading = false
  }
}

function needsTurnstile(mode, open) {
  if (verifyToken || (mode !== 0 && !(mode === 2 && open))) return false
  if (!verifyShow.value || botJsError.value) showTurnstile()
  else if (!turnstileLoading) notify('botVerifyMsg')
  return true
}

async function submit() {
  if (busy.value) return
  const email = getEmail(form)
  if (!email) return
  if (!form.password) return notify('emptyPwdMsg')
  const { loginVerify, loginVerifyOpen } = settingStore.settings
  if (needsTurnstile(loginVerify, loginVerifyOpen)) return
  const token = verifyToken
  loginLoading.value = true
  try {
    const data = await login(email, form.password, token)
    await saveToken(data.token)
  } catch (res) {
    if (res?.code === 400) settingStore.settings.loginVerifyOpen = true
    if (isLogin.value && (token || res?.code === 400)) showTurnstile()
  } finally {
    loginLoading.value = false
  }
}

async function submitRegister() {
  if (busy.value || settingStore.settings.register !== 0) return
  const email = getEmail(registerForm, true)
  if (!email) return
  if (!registerForm.password) return notify('emptyPwdMsg')
  if (registerForm.password.length < 6) return notify('pwdLengthMsg')
  if (registerForm.password !== registerForm.confirmPassword) return notify('confirmPwdFailMsg')
  const { registerVerify, regVerifyOpen } = settingStore.settings
  if (needsTurnstile(registerVerify, regVerifyOpen)) return
  const token = verifyToken
  registerLoading.value = true
  try {
    const result = await register({ email, password: registerForm.password, token, code: registerForm.code })
    show.value = 'login'
    Object.assign(registerForm, { email: '', password: '', confirmPassword: '', code: '' })
    form.email = email.slice(0, -suffix.length)
    form.password = ''
    settingStore.settings.regVerifyOpen = result.regVerifyOpen
    ElMessage({ message: t('regSuccessMsg'), type: 'success', plain: true })
  } catch (res) {
    if (res?.code === 400) settingStore.settings.regVerifyOpen = true
    if (!isLogin.value && (token || res?.code === 400)) showTurnstile()
  } finally {
    registerLoading.value = false
  }
}

async function saveToken(token) {
  localStorage.setItem('token', token)
  websiteConfig().then(setting => {
    settingStore.settings = setting
    settingStore.domainList = setting.domainList
    document.title = setting.title
  }).catch(e => console.error(e))
  const user = await loginUserInfo()
  accountStore.currentAccountId = user.account.accountId
  accountStore.currentAccount = user.account
  userStore.user = user
  permsToRouter(user.permKeys).forEach(data => router.addRoute('layout', data))
  await router.replace({ name: 'layout' })
  uiStore.showNotice()
}

const loginFns = {
  linuxdo: oauthLinuxDoLogin,
  github: oauthGithubLogin,
  google: oauthGoogleLogin
}
const oauthProviders = computed(() => [
  { key: 'google', label: 'Google', icon: 'devicon:google' },
  { key: 'github', label: 'GitHub', icon: 'codicon:github-inverted' },
  { key: 'linuxdo', label: 'LinuxDo', icon: '/image/linuxdo.webp', iconType: 'image' }
].filter(p => settingStore.settings[p.key + 'Switch'] === 0))

function oauthLogin(provider) {
  const clientId = settingStore.settings[provider + 'ClientId']
  const redirectUri = encodeURIComponent(window.location.origin + '/login')
  sessionStorage.setItem('oauthProvider', provider)
  const urls = {
    linuxdo: `https://connect.linux.do/oauth2/authorize?client_id=${clientId}&redirect_uri=${redirectUri}&response_type=code&scope=openid+profile+email&state=${provider}`,
    github: `https://github.com/login/oauth/authorize?client_id=${clientId}&redirect_uri=${redirectUri}&scope=user:email&state=${provider}`,
    google: `https://accounts.google.com/o/oauth2/v2/auth?client_id=${clientId}&redirect_uri=${redirectUri}&response_type=code&scope=openid+profile+email&state=${provider}`
  }
  window.location.href = urls[provider]
}

async function oauthGetUser() {
  const code = new URLSearchParams(window.location.search).get('code')
  if (!code) return
  const keys = Object.keys(loginFns)
  const provider = keys.includes(route.query.state) ? route.query.state : sessionStorage.getItem('oauthProvider')
  if (!keys.includes(provider)) return
  oauthLoading.value = true
  sessionStorage.removeItem('oauthProvider')
  window.history.replaceState({}, '', window.location.origin + window.location.pathname)
  try {
    const data = await loginFns[provider](code, window.location.origin + '/login')
    if (data.token) return await saveToken(data.token)
    bindForm.oauthUserId = data.userInfo.oauthUserId
    showBindForm.value = true
    ElMessage({ message: '请注册绑定一个邮箱', type: 'warning', duration: 4000, plain: true })
  } catch {
    // 请求错误由项目的请求拦截器处理。
  } finally {
    oauthLoading.value = false
  }
}
oauthGetUser()

async function bind() {
  if (busy.value) return
  const email = getEmail(bindForm, true)
  if (!email) return
  bindLoading.value = true
  try {
    const data = await oauthBindUser({ email, oauthUserId: bindForm.oauthUserId, code: bindForm.code })
    await saveToken(data.token)
  } catch {
    // 请求错误由项目的请求拦截器处理。
  } finally {
    bindLoading.value = false
  }
}

const lake = ref(null)
let resizeObserver
let frame
function resizeSky() {
  cancelAnimationFrame(frame)
  frame = requestAnimationFrame(() => {
    const canvas = lake.value
    if (canvas?.clientWidth && canvas.clientHeight) paintLake(canvas, canvas.clientWidth, canvas.clientHeight)
  })
}
onMounted(() => {
  document.title = 'CMail'
  resizeSky()
  if (typeof ResizeObserver !== 'undefined') {
    resizeObserver = new ResizeObserver(resizeSky)
    resizeObserver.observe(lake.value)
  } else window.addEventListener('resize', resizeSky)
})
onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  window.removeEventListener('resize', resizeSky)
  cancelAnimationFrame(frame)
})
function starStyle(n) {
  return {
    left: (n * 37.12 % 97 + 1) + '%',
    top: (n * 17.23 % 44 + 2) + '%',
    animationDelay: -n * .77 + 's',
    animationDuration: (3 + n % 5) + 's'
  }
}
// 夜色山湖：只在尺寸变化时绘制底图，动画由 CSS 独立处理。
function paintLake(canvas, width, height) {
  const ratio = Math.min(2, window.devicePixelRatio || 1, 2560 / Math.max(width, height))
  canvas.width = Math.round(width * ratio)
  canvas.height = Math.round(height * ratio)
  const c = canvas.getContext('2d')
  if (!c) return
  const w = 1440, h = 1000
  c.scale(canvas.width / w, canvas.height / h)
  let seed = 27
  const rnd = () => (seed = seed * 16807 % 2147483647) / 2147483647
  const grd = (top, bottom, stops) => {
    const g = c.createLinearGradient(0, top, 0, bottom)
    stops.forEach(([p, color]) => g.addColorStop(p, color))
    return g
  }
  const wash = (x,y,r,s,color) => {
    c.save()
    c.translate(x,y)
    c.scale(r,s)
    const g = c.createRadialGradient(0,0,0,0,0,1)
    g.addColorStop(0,color)
    g.addColorStop(1,color.slice(0,7)+'00')
    c.fillStyle = g
    c.fillRect(-1,-1,2,2)
    c.restore()
  }
  c.fillStyle = grd(0,755,[[0,'#09132e'],[.35,'#21437c'],[.62,'#6e97c9'],[.85,'#f0b6b5'],[1,'#ffdbab']])
  c.fillRect(0,0,w,h)
  wash(330,520,625,340,'#fac4d984')
  wash(890,155,580,330,'#4241a253')
  for (let i=0; i<1600; i++) {
    const x=rnd()*w,y=rnd()*610, r=rnd()**4*1.55+.25
    c.fillStyle='rgba(255,250,239,'+ ((.2+.76*rnd())*(1-y/680)) +')'
    c.beginPath()
    c.arc(x,y,r,0,Math.PI*2)
    c.fill()
    if(r>1.55 && y<390) wash(x,y,8,8,'#fff5de36')
  }
  const compact = width <= 760
  const mx=compact ? 720 : width <= 900 ? 300 : 412, my=compact ? 95 : 312, mr=compact ? 124 : 74
  wash(mx,my,310,compact ? 310*width/height/1.44 : 310,'#ffdfba4a')
  wash(mx,my,157,compact ? 157*width/height/1.44 : 157,'#fff5db7c')
  wash(mx,my,95,compact ? 95*width/height/1.44 : 95,'#ffeacc94')
  c.save()
  c.translate(mx,my)
  c.scale(Math.min(1,height/width*1.44),Math.min(1,width/height/1.44))
  c.beginPath()
  c.arc(0,0,mr,0,Math.PI*2)
  c.clip()
  c.fillStyle=grd(-mr,mr,[[0,'#fffef2'],[1,'#ffdfbd']])
  c.fillRect(-mr,-mr,mr*2,mr*2)
  for(let i=0;i<75;i++) wash(rnd()*140-70,rnd()*140-70,6+rnd()*24,4+rnd()*17,'#d5836220')
  c.restore()
  for (let i=0;i<60;i++) {
    const x=rnd()*w,y=rnd()*210+395
    wash(x,y,90+rnd()*360,2+rnd()*14,'#ffdcc533')
  }
  const pine=(x,y,s,color) => {
    c.fillStyle=color
    c.fillRect(x-.018*s,y-s,.036*s,s)
    c.beginPath()
    for(let j=0;j<13;j++){
      const a=j/13, b=y-s+a*s, d=s*(.017+a*.21)
      c.moveTo(x,b-.1*s)
      c.lineTo(x-d*(.68+rnd()*.5),b+.07*s)
      c.lineTo(x-d*.35,b+.04*s)
      c.lineTo(x,b+.09*s)
      c.lineTo(x+d*.35,b+.04*s)
      c.lineTo(x+d*(.68+rnd()*.5),b+.07*s)
    }
    c.fill()
  }
  const ridge=(points, top,base,rough,trees=0) => {
    let path = points
    for(let i=0;i<7;i++) {
      const next=[path[0]]
      for(let k=1;k<path.length;k++) {
        const [x,y]=path[k-1], [X,Y]=path[k]
        next.push([(x+X)/2,(y+Y)/2+(rnd()-.5)*rough*.59**i],path[k])
      }
      path=next
    }
    c.beginPath()
    c.moveTo(path[0][0],path[0][1])
    for(const [x,y] of path) c.lineTo(x,y)
    const bottom = trees && trees!==48 ? Math.max(750, path[0][1], path.at(-1)[1]) : h+1
    if (path.at(-1)[0] !== w) c.lineTo(path.at(-1)[0]+(trees>18?56:32),bottom+2)
    if(path.at(-1)[0]===w) c.lineTo(w,bottom)
    if (path[0][0] !== 0) c.lineTo(path[0][0]-(trees>18?56:32),bottom+2)
    if(path[0][0]===0) c.lineTo(0,bottom)
    c.closePath()
    c.fillStyle=grd(Math.min(...points.map(p=>p[1])),Math.max(...points.map(p=>p[1])),[[0,top],[1,base]])
    c.fill()
    if(trees) for (let i=0;i<path.length;i+=2) {
      const [x,y]=path[i]
      pine(x,y+2,(.35+rnd())*trees,top)
    }
  }
  ridge([[0,475],[150,577],[248,558],[403,659],[560,564],[715,606],[840,486],[985,570],[1440,443]],'#77779f','#e9b8b6',49)
  ridge([[0,545],[143,520],[255,617],[370,689],[480,655],[622,595],[706,612],[879,539],[1140,602],[1440,505]],'#505f8a','#c6a7be',42)
  ridge([[0,561],[105,618],[266,678],[409,710],[580,667],[730,642],[1000,547],[1440,607]],'#354f7a','#9d8caf',35)
  for(let i=0;i<20;i++) wash(rnd()*1180,679+rnd()*31,320,27,'#ffe6d637')
  c.fillStyle=grd(746,1000,[[0,'#d6b0bc'],[.28,'#8983a5'],[.65,'#315582'],[1,'#112845']])
  c.fillRect(0,746,w,254)
  wash(mx,746,430,150,'#ffcdaf8c')
  ridge([[0,574],[130,664],[260,705],[426,746],[655,758],[1440,748]],'#293d62','#605d82',15,6)
  ridge([[522,750],[690,721],[877,630],[1080,605],[1440,505]],'#1b345c','#455d83',24,12)
  ridge([[0,610],[122,682],[192,738],[315,775]],'#142f52','#2e4366',22,24)
  ridge([[650,786],[818,742],[981,711],[1250,596],[1440,575]],'#102748','#243e61',24,22)
  for(let i=0;i<1500;i++) {
    const x=rnd()*w, y=751+rnd()*150
    c.fillStyle='rgba(8,24,57,'+(.23*(1-Math.abs(x-mx)/w))+')'
    c.fillRect(x,y,8+rnd()*55,rnd()*2)
    c.fillStyle='rgba(248,211,209,'+(.3*rnd())+')'
    c.fillRect(rnd()*w,y,6+rnd()*115,rnd()*1.6)
  }
  for(let i=0;i<750;i++) {
    const f = rnd(), y=749+f*165
    c.fillStyle='rgba(255,225,180,'+(.62*(1-f)*rnd())+')'
    c.fillRect(mx+(rnd()-.5)*(70+f*160), y, rnd()*(14+35*f), rnd()*2+0.5)
  }
  ridge([[0,733],[110,795],[255,840],[415,933],[665,956],[980,877],[1440,757]],'#0a1f3b','#09182c',20,48)
  for (let i=0;i<86;i++) {
    const x=rnd()*900
    pine(x,865+x*.34,(1.2-x/1000)*(35+rnd()*218),'#09182c')
  }
  for (let i=0;i<38;i++) pine(740+rnd()*700,1015,90+rnd()*180,'#09182c')
  for (let i=0;i<22;i++) {
    const x=270+rnd()*47,y=725+rnd()*18
    wash(x,y,8,7,'#ffbd6194')
    c.fillStyle='#ffdf96'
    c.fillRect(x,y,2.2,1.9)
  }
}
</script>
<style scoped>
.cm-page {
  --accent: #385bcd;
  --ink: #172949;
  --muted: #53657c;
  --field: #ffffffed;
  --line: #d3deed;
  position: fixed;
  inset: 0;
  isolation: isolate;
  overflow: auto;
  overscroll-behavior: contain;
  display: flex;
  align-items: safe center;
  justify-content: flex-end;
  background: #10294b;
  color: var(--ink);
  padding: 32px clamp(32px, 9vw, 200px);
}
.cm-sky, .cm-landscape, .cm-wait {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
}
.cm-sky {
  overflow: hidden;
  z-index: -1;
  pointer-events: none;
}
.cm-mist {
  position: absolute;
  inset: 37% -20% 31%;
  background: radial-gradient(ellipse 25% 6% at 37% 45%, #fff4eb33, transparent),
              radial-gradient(ellipse 30% 5% at 17% 65%, #ffe8f442, transparent),
              radial-gradient(ellipse 20% 7% at 70% 20%, #dbdeff3d, transparent);
  animation: cm-drift 38s ease-in-out infinite alternate;
}
.cm-star {
  position: absolute;
  height: 2px;
  width: 2px;
  background: #fff7de;
  border-radius: 50%;
  box-shadow: 0 0 6px #fffcdf;
  animation: cm-twinkle 4s ease-in-out infinite alternate;
}
.cm-shoot {
  position: absolute;
  left: 45%;
  top: 9%;
  width: 124px;
  height: 2px;
  opacity: 0;
  border-radius: 60%;
  background: linear-gradient(90deg, #fffde9, #fff4e7a3 14%, transparent);
  transform: rotate(-30deg);
  animation: cm-meteor 13s 1s linear infinite;
}
.cm-second { left: 27%; top: 15%; animation-delay: 7s; animation-duration: 21s; }
@keyframes cm-twinkle { from { opacity: .12; } to { opacity: 1; } }
@keyframes cm-drift { from { transform: translateX(-4%); } to { transform: translateX(5%); } }
@keyframes cm-meteor {
  0% { transform: translate(0,0) rotate(-30deg); opacity: 0; }
  3% { opacity: .95; }
  12%, 100% { transform: translate(-340px,196px) rotate(-30deg); opacity: 0; }
}
.cm-wait {
  z-index: 2;
  display: grid;
  place-items: center;
  color: white;
  background: #09214080;
}
.cm-card {
  width: min(100%, 434px);
  flex-shrink: 0;
  min-width: 0;
  padding: 42px 38px 34px;
  background: linear-gradient(135deg, #fffffffa, #f2f6ffeb);
  border-radius: 26px;
  border: 1px solid #ffffffb8;
  box-shadow: 0 25px 80px #08173345, 0 4px 20px #1024581a, inset 0 1px 0 #fff;
  backdrop-filter: blur(20px);
}
.cm-header { margin-bottom: 29px; }
.cm-header h1 {
  display: flex;
  align-items: center;
  gap: 13px;
  font-size: 34px;
  line-height: 1.2;
  font-weight: 740;
  letter-spacing: -1.5px;
}
.cm-logo {
  width: 44px;
  height: 44px;
  background: linear-gradient(145deg, #70a5ff, #4567e5 54%, #5541bf);
  border-radius: 14px;
  display: grid;
  place-items: center;
  box-shadow: 0 5px 12px #375cc530, inset 0 1px 1px #ffffff87;
}
.cm-logo i {
  width: 26px;
  height: 19px;
  position: relative;
  border-radius: 4px;
  background: #fff;
  overflow: hidden;
}
.cm-logo i::before {
  content: '';
  position: absolute;
  inset: 0;
  background: #5174df;
  clip-path: polygon(0 0, 50% 48%, 100% 0, 100% 13%, 50% 61%, 0 13%);
}
.cm-header p { font-size: 14px; color: var(--muted); margin-top: 15px; }
.cm-form, .cm-providers { display: grid; grid-template-columns: minmax(0,1fr); gap: 16px; }
.cm-form :deep(.el-input) {
  --el-input-height: 50px;
  --el-input-text-color: var(--ink);
  --el-input-placeholder-color: #74849b;
  --el-input-bg-color: var(--field);
  --el-input-border-color: var(--line);
  --el-input-focus-border-color: #6080e9;
  --el-input-hover-border-color: #9eafe0;
  --el-input-border-radius: 12px;
  font-size: 15px;
}
.cm-form :deep(.el-input__wrapper) { padding: 0 16px; }
.cm-account :deep(.el-input__wrapper) { padding-right: 4px; }
.cm-account :deep(.el-input-group__append) {
  background: var(--field);
  box-shadow: 0 1px 0 var(--line) inset, 0 -1px 0 var(--line) inset, -1px 0 0 var(--line) inset;
  padding: 0 15px 0 8px;
  border-radius: 0 12px 12px 0;
  font-size: 14px;
  color: var(--muted);
  cursor: default;
  color: var(--muted) !important;
}
.cm-account:focus-within :deep(.el-input-group__append) { --line: #6080e9; }
.cm-domain { white-space: nowrap; }
.cm-verify { min-width: 0; color: var(--muted); }
.cm-verify [role=alert] { display: block; color: #b34a50; }
.cm-submit.el-button {
  margin: 3px 0 0;
  width: 100%;
  height: 50px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(110deg, #366be4, #4d53c9);
  box-shadow: 0 7px 16px #345ac326;
  color: white;
  font-weight: 600;
  font-size: 16px;
  letter-spacing: 1px;
  transition: filter .2s;
}
.cm-submit:not(:disabled):hover { filter: brightness(1.09); }
.cm-submit:disabled { opacity: .76; }
.cm-providers { margin-top: 14px; gap: 10px; }
.cm-providers .el-button {
  margin: 0;
  height: 44px;
  border-radius: 12px;
  background: var(--field);
  border-color: var(--line);
  color: var(--ink);
}
.cm-providers .el-button :deep(span) { gap: 8px; }
.cm-switch { font-size: 14px; margin-top: 23px; color: var(--muted); text-align: center; }
.cm-switch button { color: var(--accent); font-weight: 600; padding: 5px; cursor: pointer; }
.cm-switch button:disabled { opacity: .65; cursor: default; }
.cm-switch button:hover:not(:disabled) { text-decoration: underline; text-underline-offset: 4px; }
.cm-page button:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }
:global(html.dark) .cm-page {
  --ink: #f5f7ff;
  --accent: #9dbbff;
  --muted: #c4d2ea;
  --line: #425472;
  --field: #0d1c34c7;
}
:global(html.dark) .cm-card {
  background: linear-gradient(145deg, #162c4af7, #0e1c33f0);
  box-shadow: 0 20px 75px #03122860;
  border-color: #cbd9ff4d;
}
@media (max-width: 1000px) {
  .cm-page { padding-inline: 5vw; }
  .cm-card { width: min(100%, 400px); padding-inline: 30px; }
}
@media (max-width: 760px) {
  .cm-page { justify-content: center; padding: 24px 16px; }
  .cm-card { padding: 30px 24px 24px; border-radius: 22px; }
  .cm-header { margin-bottom: 22px; }
  .cm-header h1 { font-size: 29px; }
  .cm-header p { margin-top: 12px; }
  .cm-logo { width: 39px; height: 39px; }
  .cm-form { gap: 13px; }
  .cm-form :deep(.el-input) { font-size: 16px; --el-input-height: 48px; }
  .cm-switch { margin-top: 17px; }
}
@media (max-width: 760px) and (min-height: 700px) {
  .cm-page { padding-top: 17vh; }
}
@media (max-width: 385px) {
  .cm-card { padding-inline: 16px; }
  .cm-account :deep(.el-input-group__append) { padding: 0 9px 0 4px; font-size: 13px; }
  .cm-form :deep(.el-input__wrapper) { padding-left: 11px; }
}
@media (max-height: 540px) {
  .cm-page { padding-block: 14px; }
  .cm-card { padding-block: 20px; }
  .cm-header { margin-bottom: 16px; }
  .cm-header p { margin-top: 6px; }
  .cm-switch { margin-top: 12px; }
}
@media (prefers-reduced-motion: reduce) {
  .cm-star, .cm-mist, .cm-shoot { animation: none; }
  .cm-shoot { display: none; }
}
</style>
