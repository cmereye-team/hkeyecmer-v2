<script lang="ts" setup>
import type { FormInstance, FormRules } from 'element-plus'
// compiler macro
definePageMeta({
  layout: 'page',
})
const { t } = useLang()
const locale = useState<string>('locale.setting')
const getAttributionPayload = (): string => {
  // 1. 严格环境守卫：如果是 SSR/Prerender，或服务端未挂载 window，立即返回空字符串
  if (process.server || typeof window === 'undefined') {
    return ''
  }

  // 2. 确保只在客户端真正运行时才读取 BOM API
  const currentUrl = window.location.href
  const currentPath = window.location.pathname

  let firstLanding = currentUrl
  let pageTrail: string[] = [currentPath]
  let finalGclid = ''

  try {
    firstLanding = localStorage.getItem('_first_landing_url') || currentUrl
    pageTrail = JSON.parse(localStorage.getItem('_page_trail') || '[]')
    finalGclid = localStorage.getItem('_cmer_gclid') || ''
  } catch (e) {}

  return `【當前頁面】${currentUrl} | 【初始來源】${firstLanding} | 【gclid】${
    finalGclid || '無'
  } | 【軌跡】${pageTrail.join(' ➡ ')}`
}

const cities = computed(() => [
  t('components.footerInfo.Instagram'),
  t('components.footerInfo.YouTube'),
  t('components.footerInfo.Google'),
  t('components.footerInfo.Facebook'),
  t('components.footerInfo.sidekicker'),
  t('components.footerInfo.staff'),
  t('components.footerInfo.website'),
  t('components.footerInfo.leaflet'),
])

const formSize = ref('default')
const ruleFormRef = ref<FormInstance>()
const ruleForm = reactive({
  name: '',
  phone: '+852',
  email: '',
  region: '',
  type: [],
  rest: '',
  desc: '',
})

const telValidator = (rule: any, value: any, callback: any) => {
  if (!value) {
    callback(new Error('請輸入手機號'))
  } else if (value === '+852') {
    callback(new Error('請輸入手機號'))
  } else {
    callback()
  }
}

const rules = reactive<FormRules>({
  name: [{ required: true, message: '請輸入姓名', trigger: 'change' }],
  phone: [{ required: true, validator: telValidator, trigger: 'change' }],
  // email: [
  //   { required: true, message: '請輸入電郵地址', trigger: 'change' },
  //   { type: 'email', message: '請輸入正確的電子郵件地址', trigger: 'change' },
  // ],
  region: [
    {
      required: true,
      message: '請選擇日期',
      trigger: 'change',
    },
  ],
  desc: [{ required: true, message: '請輸入訊息', trigger: 'change' }],
})

const submitForm = async (formEl: FormInstance | undefined) => {
  if (!formEl) return
  await formEl.validate((valid, fields) => {
    if (valid) {
      postData()
      commitToCms()
      resetForm(formEl) // 成功提交清空表单内容
    }
  })
}

const postData = async () => {
  let _message = `姓名：${ruleForm.name}
電話號碼：${ruleForm.phone}
電郵地址：${ruleForm.email}
預約日期：${ruleForm.region}
從哪裏找到網站：${ruleForm.type}
其他：${ruleForm.rest}
訊息：${ruleForm.desc}
來源：${location.href}`
  let _data = 'message=' + encodeURIComponent(_message)

  let { data }: any = await useFetch('/proxy/robot/send', {
    method: 'post',
    headers: {
      'Content-Type': 'application/json;charset=UTF-8',
    },
    query: {
      access_token:
        '45e9c7b82a844734579e37790bf19b638f2b7cb4844bd039a87775dd7b2f7028',
    },
    body: {
      msgtype: 'text',
      text: {
        content: _message,
      },
    },
  })

  // let res = data.value
  // if (res == '发送成功！') {
  //   ElMessage({
  //     showClose: true,
  //     message: '表單提交成功！我們會盡快回覆閣下。',
  //     type: 'success',
  //     duration: 0
  //   })
  //   localStorage.setItem('contactForm',JSON.stringify(ruleForm))
  // }
  // commitToCms()
}
const commitToCms = async () => {
  let _formData = new FormData()
  _formData.append('contacts', ruleForm.name)
  _formData.append('yysj', ruleForm.region)
  _formData.append('mobile', ruleForm.phone)
  _formData.append('email', ruleForm.email)
  _formData.append('content', ruleForm.desc)
  // _formData.append('ly', location.href)
  const attributionSource =
    getAttributionPayload() ||
    (typeof window !== 'undefined' ? window.location.href : '')
  _formData.append('ly', attributionSource)
  _formData.append(
    'dz',
    ruleForm.type.join('，') + (ruleForm.rest ? `，${ruleForm.rest}` : '')
  )
  _formData.append('paramsNoCheck', '1')
  let { data }: any = await useFetch(
    'https://hkcmereye.com/api.php/cms/addmsg',
    {
      method: 'post',
      body: _formData,
    }
  )
  let res = JSON.parse(data.value)
  if (res) {
    if (res.code) {
      ElMessage({
        showClose: true,
        message: '表單提交成功！我們會盡快回覆閣下。',
        type: 'success',
        duration: 0,
      })
      localStorage.setItem('contactForm', JSON.stringify(ruleForm))
    } else {
      ElMessage({
        showClose: true,
        message: res.data,
        type: 'error',
      })
    }
  } else {
    ElMessage({
      showClose: true,
      message: '服务异常，请稍后重试',
      type: 'error',
    })
  }
}

const resetForm = (formEl: FormInstance | undefined) => {
  if (!formEl) return
  formEl.resetFields()
}

defineProps({
  bg: {
    type: [String, Object],
    default: undefined,
  },
  co: {
    type: [String, Object],
    default: undefined,
  },
  formTitleColor: {
    type: [String],
    default: '',
  },
  isShowTopTitle: {
    type: Boolean,
    default: false,
  },
  formbgimg: {
    type: String,
    default:
      // 'https://statichk.cmermedical.com/opd/2025/index/09/01j8y4yx2h7p5d1kq4sm3r9n8g.webp',
      'https://statichk.cmermedical.com/hkcmereye/ambassador/ambassador-appointment-form.webp',
  },
  infoTextColor: {
    type: String,
    default: '#fff',
  },
})

const disabledDate = (time: Date) => {
  // console.log(time.getTime(),Date.now())
  // return time.getTime() < Date.now() - 8.64e7
  const today = new Date().setHours(0, 0, 0, 0)
  return time.getTime() < today
}
</script>

<template>
  <div class="form" :style="bg">
    <img class="formbgimg" :src="formbgimg" alt="" />
    <div v-if="isShowTopTitle" class="formTopTitle">
      <div>預約</div>
      <div>BOOKING</div>
    </div>
    <div>
      <div v-show="!isShowTopTitle" :style="formTitleColor">
        <div>{{ $t('components.footerInfo.text1') }}</div>
        <div>{{ $t('components.footerInfo.text2') }}</div>
      </div>
      <div>
        <div class="md:px-3 lg:px-0">
          <el-form
            ref="ruleFormRef"
            :model="ruleForm"
            :rules="rules"
            class="demo-ruleForm"
            :class="{ 'demo-ruleForm-en': locale === 'en' }"
            :size="'default'"
            status-icon
          >
            <el-form-item prop="name">
              <el-input
                v-model="ruleForm.name"
                :placeholder="$t('components.footerInfo.placeholder1')"
                clearable
              />
            </el-form-item>
            <el-form-item prop="phone">
              <el-input
                v-model="ruleForm.phone"
                maxlength="12"
                :placeholder="$t('components.footerInfo.placeholder2')"
                clearable
              />
            </el-form-item>
            <el-form-item prop="email">
              <el-input
                v-model="ruleForm.email"
                :placeholder="$t('components.footerInfo.placeholder3')"
                clearable
              />
            </el-form-item>
            <el-form-item prop="region">
              <el-date-picker
                v-model="ruleForm.region"
                type="date"
                format="YYYY/MM/DD"
                value-format="YYYY-MM-DD"
                :placeholder="$t('components.footerInfo.placeholder4')"
                :size="'large'"
                :editable="false"
                :disabled-date="disabledDate"
                @focus.prevent
              />
              <template #prev-year>
                <span></span>
              </template>
              <template #next-year>
                <span></span>
              </template>
            </el-form-item>
            <el-form-item
              prop="type"
              :label="$t('components.footerInfo.label1')"
            >
              <el-checkbox-group v-model="ruleForm.type" clearable>
                <el-checkbox
                  v-for="serve in cities"
                  :key="serve"
                  class="serve"
                  :label="serve"
                  name="type"
                  >{{ serve }}</el-checkbox
                >
                <el-form-item
                  class="rest"
                  :label="$t('components.footerInfo.rest')"
                >
                  <input v-model="ruleForm.rest" />
                </el-form-item>
              </el-checkbox-group>
            </el-form-item>
            <el-form-item prop="desc">
              <el-input
                v-model="ruleForm.desc"
                type="textarea"
                :rows="2"
                :placeholder="$t('components.footerInfo.placeholder5')"
              />
            </el-form-item>
          </el-form>
        </div>
        <div class="info_text" :style="{ color: infoTextColor }">
          {{ $t('components.footerInfo.infoText') }}
        </div>
        <div id="submitForm" :style="co" @click="submitForm(ruleFormRef)">
          {{ $t('components.footerInfo.submitForm') }}
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.form {
  position: relative;
  .formbgimg {
    position: absolute;
    z-index: 0;
    bottom: 0;
    left: 7%;
    width: 20%;
    max-width: 672px;
  }
  & > div {
    background: rgba(0, 0, 0, 0);
    padding-top: 60px;
    padding-bottom: 50px;
    // width: 845px;
    margin: auto;

    & > div:nth-child(1) {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-size: 28px;
      font-weight: normal;
      font-stretch: normal;
      line-height: 40px;
      letter-spacing: 0px;
      color: #ffffff;
      text-align: center;
    }

    & > div:nth-child(2) {
      // margin: 0 535px;
      margin-top: 60px;
      width: 100%;
      max-width: 845px;
      // margin: 0 ;
      margin-left: calc(800 / 1920 * 100%);
      // display: flex;
      :deep(.el-form) {
        display: flex;
        flex-direction: row;
        flex-wrap: wrap;
        justify-content: space-between;
        position: relative;
        z-index: 1;
      }

      :deep(.el-form) {
        & > .el-form-item:nth-child(5) {
          width: 100%;
          background: #ffffffd9;
          box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1),
            0 2px 4px -2px rgb(0 0 0 / 0.1);
          border-radius: 5px;
          padding: 26px 32px 27px 18px;
          display: flex;
          flex-direction: column;
          align-items: flex-start;
        }

        & > .el-form-item:nth-child(6) {
          width: 100%;
          min-height: 84px;
        }
      }
      :deep(.el-date-editor.el-input, .el-date-editor.el-input__wrapper) {
        width: 100%;
        background-color: inherit;
      }
      :deep(.el-input--large .el-input__wrapper) {
        width: 100%;
        background: #ffffffd9;
        box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1),
          0 2px 4px -2px rgb(0 0 0 / 0.1);
      }
      :deep(.el-form-item) {
        width: 340px;
      }

      :deep(.el-form-item--default) {
        margin-bottom: 50px;
      }
      :deep(.el-form-item--default:last-child) {
        margin-bottom: 0;
      }

      :deep(.el-form-item__label) {
        font-family: none;
        font-size: 22px;
        font-weight: normal;
        font-stretch: normal;
        line-height: 40px;
        letter-spacing: 0px;
        color: #333;
      }
      :deep(.el-date-picker__next-btn button) {
        display: none;
      }
      :deep(.el-input__inner) {
        height: 50px;
        font-family: none;
        padding: 14px;
        font-size: 22px;
        font-weight: normal;
        font-stretch: normal;
        line-height: 40px;
        letter-spacing: 0px;
        color: #333;
      }

      :deep(.el-textarea__inner) {
        font-family: none;
        font-size: 22px;
        letter-spacing: 0px;
        color: #333;
        padding: 18px;
        field-sizing: content;
        background-color: #ffffffd9;
        box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1),
          0 2px 4px -2px rgb(0 0 0 / 0.1);
      }

      :deep(.el-select) {
        width: 100%;
      }

      :deep(.el-checkbox-group) {
        flex: 4;
        margin-top: 25px;
      }

      :deep(.el-form-item__content) {
        align-content: space-between;
        align-items: normal;
        // margin: 25px 0;
      }

      :deep(.el-checkbox__input.is-checked .el-checkbox__inner) {
        background-color: #73b6af;
        border-color: #73b6af;
      }

      .rest {
        margin-bottom: 0;
        display: flex;
        align-items: flex-end;
        float: right;
        :deep(.el-form-item__label) {
          font-family: none;
          font-size: 18px;
          font-weight: normal;
          font-stretch: normal;
          line-height: 40px;
          letter-spacing: 1px;
          color: #333;
          padding-left: 15px;
          display: flex;
          height: 37px;
          align-content: flex-end;
        }

        & > :deep(.el-form-item__content) > input {
          border-bottom: 1px solid #d2d2d3;
          outline: none;
          width: 120px;
          margin: 0;
        }

        & > :deep(.el-form-item__label) {
          padding-left: 0;
        }
      }

      :deep(.el-checkbox) {
        width: 25%;
      }
      .demo-ruleForm-en {
        :deep(.el-checkbox) {
          &:nth-of-type(n + 5) {
            width: 50%;
          }
        }
      }

      :deep(.el-checkbox__label) {
        font-family: none;
        font-size: 18px;
        font-weight: normal;
        font-stretch: normal;
        line-height: 40px;
        letter-spacing: 1px;
        color: #333;
        padding-left: 15px;
      }
    }

    #submitForm {
      cursor: pointer;
      margin: auto;
      margin-top: 34px;
      font-family: none;
      font-size: 30px;
      font-weight: normal;
      font-stretch: normal;
      line-height: 2.2;
      text-align: center;
      letter-spacing: 3px;
      color: #73b6af;
      background-color: #ffffff;
      background-attachment: fixed;
      width: 201px;
      height: 68px;
      border-radius: 34px;
      position: relative;
      z-index: 1;
    }
  }
  .info_text {
    font-size: 16px;
    text-align: center;
    margin-top: 10px;
    letter-spacing: 2px;
    // color: #fff;
  }
}
:deep(.el-input__inner::placeholder),
:deep(.el-textarea__inner::placeholder),
:deep(.el-input .el-input__icon) {
  color: #333;
}
@media screen and (min-width: 1280px) {
  .form .formbgimg {
    width: 25%;
    left: 0;
  }
}
@media screen and (min-width: 1920px) {
  .form {
    .formbgimg {
      width: 35%;
      left: calc((100% - 1920px) / 2 + (1920px / 100));
    }
  }
}
@media (min-width: 768px) and (max-width: 1460px) {
  .form {
    & > div {
      & > div:nth-child(2) {
        margin-left: auto;
        margin-right: auto;
        // width: 60%;
      }
    }
  }
}
@media screen and (max-width: 768px) {
  .form {
    .formbgimg {
      width: 100%;
      left: 3%;
    }
    .formTopTitle {
      color: #fff;
      display: flex;
      align-items: center;
      flex-direction: column;
      padding-top: 60px;
      padding-bottom: 0px;
      & > div:first-child {
        font-size: 36px;
        display: block;
        margin-bottom: 10px;
      }
      & > div:last-child {
        font-size: 16px;
        position: relative;
        text-align: center;
        margin-top: 0;
        width: auto;
        &::before {
          content: '';
          width: 0;
          height: 0;
          border: 6px solid;
          position: absolute;
          left: -10px;
          top: 50%;
          transform: translateY(-40%);
          border-color: transparent transparent transparent #fff;
        }
      }
    }
    .info_text {
      font-size: 16px;
      text-align: center;
      margin-top: 10px;
      letter-spacing: 2px;
      box-sizing: border-box;
      padding: 0 16px;
      color: #333;
    }
    & > div {
      width: 100%;
      padding-top: 70px;
      & > div:nth-child(1) {
        padding: 0 16px;
        font-size: 16px;
        text-align: center;
        margin-bottom: 60px;
        line-height: 32px;
      }
      & > div:nth-child(2) {
        margin-top: 0;
        margin-left: 0;
        :deep(.el-form) {
          justify-content: space-around;
        }
        :deep(.el-form-item--default) {
          margin-bottom: 30px;
        }
        :deep(.el-form) {
          & > .el-form-item:nth-child(5) {
            width: calc(100% - 32px);
            border-radius: 10px;
            padding: 20px 18px 0;
          }
          & > .el-form-item:nth-child(6) {
            width: calc(100% - 32px);
          }
        }
        :deep(.el-form-item) {
          width: calc(100% - 32px);
        }
        :deep(.el-input__wrapper) {
          border-radius: 10px !important;
          background: #ffffffd9;
          box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1),
            0 2px 4px -2px rgb(0 0 0 / 0.1);
        }
        :deep(.el-date-editor.el-input, .el-date-editor.el-input__wrapper) {
          height: auto;
        }
        :deep(.el-form-item__label) {
          font-size: 16px;
          line-height: 25px;
        }
        :deep(.el-input__inner) {
          font-size: 16px;
          padding: 5px 14px;
          height: auto;
          line-height: 200%;
        }
        :deep(.el-textarea__inner) {
          border-radius: 10px !important;
          font-size: 16px;
        }
        .rest {
          float: left;
          width: 100%;
          :deep(.el-form-item__label) {
            font-size: 16px;
          }
          & > :deep(.el-form-item__content) > input {
            width: 100%;
            background-color: inherit;
          }
        }
        :deep(.el-checkbox) {
          width: 45%;
          margin-right: 10px;
        }
        .demo-ruleForm-en {
          :deep(.el-checkbox) {
            &:nth-of-type(n + 5) {
              width: 80%;
            }
          }
        }
        :deep(.el-checkbox__label) {
          font-size: 16px;
          letter-spacing: 0.2px;
          padding-left: 5px;
        }
      }
      #submitForm {
        width: max-content;
        font-size: 20px;
        padding: 0 50px;
        height: auto;
        margin-top: 20px;
      }
    }
  }
}
</style>
