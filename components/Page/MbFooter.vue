<script lang="ts" setup>
const route: any = useRoute()

const toTop = () => {
  let top = document.documentElement.scrollTop || document.body.scrollTop
  const timeTop = setInterval(() => {
    document.body.scrollTop = document.documentElement.scrollTop = top -= 50
    if (top <= 0) {
      clearInterval(timeTop)
    }
  }, 10)
}

// 滚动时向右隐藏（作用于外层 .ambassador-slider，保证整组一起滑动）
const isTransformRight = ref(false)
let animationTimer: ReturnType<typeof setTimeout> | null = null
const sliderEl = ref<HTMLElement | null>(null)

// 代言人自动轮播（2500ms 切换一次）
const ambassadors = [
  {
    name: '鄭裕玲小姐',
    to: '/2026/eye-health-ambassador/carolcheng/alexfong',
    avatar2x: 'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-dodo@2x.webp',
    avatar3x: 'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-dodo@3x.webp',
    nameImg: 'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-dodo-name-v2.svg',
    alt: '眼睛健康大使鄭裕玲小姐頭像'
  },
  {
    name: '方力申先生',
    to: '/2026/eye-health-ambassador/carolcheng/alexfong',
    avatar2x: 'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-alex@2x.webp',
    avatar3x: 'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-alex@3x.webp',
    nameImg: 'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-alex-name.svg',
    alt: '眼睛健康大使方力申先生頭像'
  }
]

const activeAmbassadorIndex = ref(0)
let sliderTimer: ReturnType<typeof setInterval> | null = null

const isCarolPage = computed(() => {
  return (
    route.path === '/2026/eye-health-ambassador/carolcheng/alexfong' ||
    route.name === 'carolcheng'
  )
})

const startAmbassadorSlider = () => {
  if (sliderTimer) {
    clearInterval(sliderTimer)
  }
  if (ambassadors.length <= 1) return

  sliderTimer = setInterval(() => {
    // 正在向右隐藏或处于 Carol 页面时不切换，避免隐藏状态跳变
    if (isTransformRight.value || isCarolPage.value) return
    activeAmbassadorIndex.value =
      (activeAmbassadorIndex.value + 1) % ambassadors.length
  }, 2500)
}

const handleScroll = () => {
  const scrollHeight = document.documentElement.scrollTop

  if (scrollHeight >= 900) {
    isShowTopBtn.value = true
  } else {
    isShowTopBtn.value = false
  }

  // 动画逻辑（只在非 Carol 页面执行）
  if (isCarolPage.value || !sliderEl.value) return

  isTransformRight.value = true

  if (animationTimer) {
    clearTimeout(animationTimer)
  }

  animationTimer = setTimeout(() => {
    isTransformRight.value = false
  }, 500)
}

const isShow = ref(false)
const touchBtnWhatsApp = () => {
  isShow.value = !isShow.value
}
const isShowTopBtn = ref(false)

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  handleScroll()
  startAmbassadorSlider()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  if (animationTimer) {
    clearTimeout(animationTimer)
  }
  if (sliderTimer) {
    clearInterval(sliderTimer)
  }
})
</script>

<template>
  <div class="mbFooter">
    <div class="mbFooter-in">
      <a class="btn_whatsApp ga-mb-bottom-WhatsApp">
        <div @click="touchBtnWhatsApp()">
          <div class="ga-mb-bottom-WhatsApp">
            <img
              class="ga-mb-bottom-WhatsApp"
              src="https://statichk.cmermedical.com/imgs/2023/07/25871528f005d41a.png"
              alt=""
            />
          </div>
          <div class="ga-mb-bottom-WhatsApp">WhatsApp</div>
        </div>
        <div v-if="isShow" class="touchBtnWhatsApp">
          <a
            href="https://api.whatsapp.com/send?phone=85260629611&text=白內障專線查詢"
            target="_blank"
          >
            <div class="ga-mb-bottom-ljzd">
              <img
                src="https://statichk.cmermedical.com/imgs/2024/06/3f25805941048474.png"
                alt=""
              />
            </div>
            <div>白內障專線</div>
          </a>
          <a
            href="https://api.whatsapp.com/send?phone=85293451508&text=你好，我想查詢"
            target="_blank"
          >
            <div>
              <img
                src="https://statichk.cmermedical.com/imgs/2024/06/8a5b747961631fa0.png"
                alt=""
              />
            </div>
            <div>一般咨詢</div>
          </a>
        </div>
      </a>
      <a
        id="ga-mb-bottom-ljzd"
        href="tel: +852 3956 2025"
        class="ga-mb-bottom-ljzd"
      >
        <div class="ga-mb-bottom-ljzd">
          <img
            class="ga-mb-bottom-ljzd"
            src="https://statichk.cmermedical.com/imgs/2023/07/8bb225b21f8baa35.png"
            alt=""
          />
        </div>
        <div class="ga-mb-bottom-ljzd">
          {{ $t('components.content.onlinContact.callNow') }}{{ '\n' }}(852)
          3956 2025
        </div>
      </a>
      <a
        id="ga-mb-bottom-xsdh"
        href="https://mqj.zoosnet.net/LR/Chatpre.aspx?id=MQJ40126824&lng=big5"
        class="ga-mb-bottom-xsdh"
      >
        <div class="ga-mb-bottom-xsdh">
          <img
            class="ga-mb-bottom-xsdh"
            src="https://statichk.cmermedical.com/imgs/2023/07/9c9ca82dbc0545a7.png"
            alt=""
          />
        </div>
        <div class="ga-mb-bottom-xsdh">
          {{ $t('components.content.onlinContact.chatNow2') }}
        </div>
      </a>
    </div>

    <div
      id="mbFooterTop"
      class="mbFooter-top backtop-mb"
      :class="{ 'mbFooter-top--carol': isCarolPage }"
    >
      <div
        ref="sliderEl"
        class="ambassador-slider transition-transform duration-300 ease-in-out"
        :class="{ 'transform-right': isTransformRight }"
      >
        <nuxt-link
          v-for="(item, index) in ambassadors"
          :key="item.to"
          class="backtop-mb-enter"
          :class="{ 'is-active': activeAmbassadorIndex === index }"
          :to="item.to"
        >
          <img
            class="enter-text enter-t1"
            src="https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-backtop-title.svg"
            alt="眼睛健康大使"
          />
          <img
            class="w-[74px]"
            :src="item.avatar2x"
            :srcset="`${item.avatar2x} 2x, ${item.avatar3x} 3x`"
            :alt="item.alt"
          />
          <img
            class="enter-text enter-t2"
            :src="item.nameImg"
            :alt="item.name"
          />
        </nuxt-link>
      </div>

      <div class="backtop-mb-main" @click="toTop">
        <img src="https://statichk.cmermedical.com/opd/svg/icon-backtop.svg" />
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.transform-right {
  transform: translateX(100vw);
}

.ambassador-slider {
  display: grid;

  .backtop-mb-enter {
    grid-area: 1 / 1;
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    transition: opacity 0.4s ease, visibility 0.4s ease;

    &.is-active {
      opacity: 1;
      visibility: visible;
      pointer-events: auto;
    }
  }
}

.mbFooter {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100vw;
  padding: 20px 0;
  background: rgba(41, 88, 163, 1);
  display: block;
  z-index: 1000;
  &-in {
    display: flex;
    & > a {
      display: flex;
      flex: 1;
      justify-content: center;
      align-items: center;
      &:not(:last-child) {
        border-right: 1px solid #fff;
      }
      & > div:nth-of-type(1) {
        margin-right: 5px;
        img {
          width: initial;
          max-width: none;
        }
      }
      & > div:nth-of-type(2) {
        white-space: pre-wrap;
        color: #fff;
        font-size: 3.61vw;
      }
      &:nth-of-type(2) {
        flex: 1.3;
      }
    }
    .btn_whatsApp {
      position: relative;
      & > div:nth-child(1) {
        border-right: none !important;
        display: flex;
        flex: 1;
        justify-content: center;
        align-items: center;
        &:not(:last-child) {
          border-right: 1px solid #fff;
        }
        & > div:nth-of-type(1) {
          width: 6.65vw;
          img {
            width: 100%;
            margin-right: 1.33vw;
          }
        }
        & > div:nth-of-type(2) {
          white-space: pre-wrap;
          color: #fff;
          font-size: 3.61vw;
        }
        &:nth-of-type(2) {
          flex: 1.5;
        }
      }
      & > div:nth-child(2) {
        position: absolute;
        bottom: calc(100% + 20px);
        left: 0;
        width: 100%;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        color: #fff;
        font-size: 3.61vw;
        & > a {
          display: flex;
          align-items: center;
          width: 100%;
          justify-content: space-around;
        }
        & > a:nth-child(1) {
          background: #e13540;
          gap: 0 7px;
          padding: 11px 5px 8px;
          & > div:nth-child(1) {
            width: 25%;
          }
          font-size: 3.2vw;
        }
        & > a:nth-child(2) {
          background: rgba(41, 88, 163, 1);
          gap: 0 7px;
          padding: 11px 5px 8px;
          & > div:nth-child(1) {
            width: 25%;
          }
          font-size: 3.2vw;
        }
      }
    }
    .btn_whatsApp::after {
      content: '';
      background: url(https://statichk.cmermedical.com/imgs/2024/06/39bf14ea24209bbc.png)
        no-repeat;
      background-size: 100%;
      width: 11px;
      height: 7px;
      right: 0;
      top: 50%;
      transform: translateY(-50%);
      position: absolute;
      z-index: 4;
      display: inline-block;
      animation: topDownCircle 2s linear infinite;
    }
  }
  &-top {
    position: absolute;
    right: 20px;
    bottom: 170px;
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 36.5px;
    &--carol {
      bottom: 260px;
      .backtop-mb-enter {
        display: none;
      }
    }
  }
}
.backtop {
  &-mb {
    &-enter {
      position: relative;
      .enter-text {
        position: absolute;
        left: 50%;
        transform: translateX(-50%);
        &.enter-t1 {
          top: -14px;
        }
        &.enter-t2 {
          bottom: -14px;
        }
      }
    }
    &-main {
      width: 34px;
      height: 34px;
    }
  }
}
@keyframes topDownCircle {
  0% {
    transform: translateY(-80%);
  }
  25% {
    transform: translateY(-50%);
  }

  75% {
    transform: translateY(-20%);
  }
  100% {
    transform: translateY(-50%);
  }
}
@media (min-width: 768px) and (max-width: 1452px) {
}
@media screen and (min-width: 768px) {
  .mbFooter {
    display: none;
  }
}
</style>