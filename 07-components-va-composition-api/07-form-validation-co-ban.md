# Giai đoạn 7 - Bài 7: Form Validation cơ bản

## Mục tiêu

Bài cuối GĐ7 — tổng kết kiến thức Component bằng cách build hệ thống **form validation**. Sau bài bạn sẽ:

- Hiểu các pattern validation phổ biến.
- Validate **realtime** với `computed`/`watch`.
- Tạo **reusable validator functions**.
- Build composable `useForm` để quản lý form state.
- Hiển thị error message UX tốt (after touch, on submit).
- Biết về **VeeValidate** và **Zod** — lib production-ready.
- Hoàn thành GĐ7 với form đăng ký đầy đủ validation.

## Lý thuyết

### 1. Cấp độ validation

#### Level 1: HTML5 built-in (đã học GĐ1)

```vue
<input
  type="email"
  required
  minlength="3"
  maxlength="20"
  pattern="[a-z]+"
  title="Chỉ chữ thường"
/>
```

Trình duyệt tự validate khi submit. **Hạn chế**:
- UI cảnh báo không tùy biến.
- Không validate cross-field (vd: confirm password).
- Không async validation (vd: check email tồn tại).

Tốt cho prototype, không đủ cho app thật.

#### Level 2: Manual reactive validation (bài này)

Tự dùng `ref` + `computed` validate.

#### Level 3: Schema validation lib (giới thiệu)

VeeValidate, Zod, Yup — production-ready, declarative.

### 2. Pattern: Validator functions

Tạo các function thuần nhận value, trả error message hoặc empty:

```javascript
// src/utils/validators.js

export const required = (value) =>
  value && String(value).trim() ? '' : 'Trường này bắt buộc';

export const email = (value) =>
  !value || /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value) ? '' : 'Email không hợp lệ';

export const minLength = (min) => (value) =>
  !value || value.length >= min ? '' : `Tối thiểu ${min} ký tự`;

export const maxLength = (max) => (value) =>
  !value || value.length <= max ? '' : `Tối đa ${max} ký tự`;

export const pattern = (regex, message) => (value) =>
  !value || regex.test(value) ? '' : message;

export const matches = (otherValue, message = 'Không khớp') => (value) =>
  value === otherValue ? '' : message;

export const minValue = (min) => (value) =>
  value === '' || value === null || Number(value) >= min ? '' : `Tối thiểu ${min}`;

// Compose nhiều validator
export function validate(value, validators) {
  for (const v of validators) {
    const error = v(value);
    if (error) return error;
  }
  return '';
}
```

Sử dụng:

```javascript
const emailError = computed(() =>
  validate(email.value, [required, email])
);

const passwordError = computed(() =>
  validate(password.value, [required, minLength(8), maxLength(50)])
);
```

### 3. Realtime validation pattern

```vue
<script setup>
import { ref, computed } from 'vue';
import { validate, required, email, minLength } from '@/utils/validators';

const formEmail = ref('');
const password = ref('');

// Computed errors
const emailError = computed(() => validate(formEmail.value, [required, email]));
const passwordError = computed(() => validate(password.value, [required, minLength(8)]));

// Tracking "touched" để chỉ hiện error sau khi user blur
const touched = ref({ email: false, password: false });

const showEmailError = computed(() => touched.value.email && emailError.value);
const showPasswordError = computed(() => touched.value.password && passwordError.value);

const isValid = computed(() => !emailError.value && !passwordError.value);

function onSubmit() {
  // Mark all as touched
  Object.keys(touched.value).forEach(k => touched.value[k] = true);

  if (!isValid.value) return;

  // submit logic
}
</script>

<template>
  <form @submit.prevent="onSubmit">
    <div>
      <label>Email</label>
      <input
        v-model="formEmail"
        @blur="touched.email = true"
        :class="{ 'has-error': showEmailError }"
      />
      <p v-if="showEmailError" class="error">{{ emailError }}</p>
    </div>

    <div>
      <label>Password</label>
      <input
        v-model="password"
        type="password"
        @blur="touched.password = true"
        :class="{ 'has-error': showPasswordError }"
      />
      <p v-if="showPasswordError" class="error">{{ passwordError }}</p>
    </div>

    <button type="submit">Submit</button>
  </form>
</template>
```

**UX rule**: chỉ hiện error **sau khi user blur** field, không phải khi mới gõ chữ đầu. Avoid "đỏ ngay từ ký tự 1".

### 4. Composable `useForm` — Tách logic

```javascript
// src/composables/useForm.js
import { ref, computed } from 'vue';

export function useForm(initialValues, rules) {
  const values = ref({ ...initialValues });
  const touched = ref(Object.fromEntries(Object.keys(initialValues).map(k => [k, false])));
  const submitted = ref(false);

  // Errors
  const errors = computed(() => {
    const result = {};
    for (const [field, validators] of Object.entries(rules)) {
      const value = values.value[field];
      for (const validator of validators) {
        const error = validator(value, values.value);
        if (error) {
          result[field] = error;
          break;
        }
      }
    }
    return result;
  });

  // Show error chỉ khi touched hoặc submitted
  const visibleErrors = computed(() => {
    const result = {};
    for (const field in errors.value) {
      if (touched.value[field] || submitted.value) {
        result[field] = errors.value[field];
      }
    }
    return result;
  });

  const isValid = computed(() => Object.keys(errors.value).length === 0);

  function touch(field) {
    touched.value[field] = true;
  }

  function reset() {
    values.value = { ...initialValues };
    Object.keys(touched.value).forEach(k => touched.value[k] = false);
    submitted.value = false;
  }

  async function handleSubmit(onSuccess) {
    submitted.value = true;
    if (isValid.value) {
      await onSuccess(values.value);
    }
  }

  return {
    values,
    errors: visibleErrors,    // chỉ visible errors
    rawErrors: errors,         // tất cả errors (kể cả chưa touch)
    isValid,
    touch,
    reset,
    handleSubmit,
  };
}
```

Sử dụng cực gọn:

```vue
<script setup>
import { useForm } from '@/composables/useForm';
import { required, email, minLength } from '@/utils/validators';

const { values, errors, isValid, touch, handleSubmit, reset } = useForm(
  {
    email: '',
    password: '',
    confirmPassword: '',
  },
  {
    email: [required, email],
    password: [required, minLength(8)],
    confirmPassword: [
      required,
      (value, allValues) =>
        value === allValues.password ? '' : 'Mật khẩu không khớp',
    ],
  }
);

async function submit() {
  await handleSubmit(async (data) => {
    console.log('Submit:', data);
    // call API
  });
}
</script>

<template>
  <form @submit.prevent="submit">
    <div>
      <label>Email</label>
      <input v-model="values.email" @blur="touch('email')" />
      <p v-if="errors.email" class="error">{{ errors.email }}</p>
    </div>

    <div>
      <label>Password</label>
      <input v-model="values.password" type="password" @blur="touch('password')" />
      <p v-if="errors.password" class="error">{{ errors.password }}</p>
    </div>

    <div>
      <label>Confirm Password</label>
      <input v-model="values.confirmPassword" type="password" @blur="touch('confirmPassword')" />
      <p v-if="errors.confirmPassword" class="error">{{ errors.confirmPassword }}</p>
    </div>

    <button type="submit" :disabled="!isValid">Submit</button>
    <button type="button" @click="reset">Reset</button>
  </form>
</template>
```

### 5. Async validation

```javascript
// Check email tồn tại (gọi API)
async function isEmailAvailable(email) {
  if (!email) return '';
  const response = await fetch(`/api/users/check-email?email=${email}`);
  const { exists } = await response.json();
  return exists ? 'Email đã được sử dụng' : '';
}
```

Composable nâng cao:

```vue
<script setup>
import { ref, watch } from 'vue';
import { useDebounce } from '@/composables/useDebounce';

const email = ref('');
const emailError = ref('');
const checking = ref(false);

const debouncedEmail = useDebounce(email, 500);

watch(debouncedEmail, async (val) => {
  if (!val) {
    emailError.value = '';
    return;
  }
  checking.value = true;
  emailError.value = await isEmailAvailable(val);
  checking.value = false;
});
</script>
```

### 6. Reusable FormField component

Để tránh lặp `<label>` + `<input>` + `<p error>`:

```vue
<!-- FormField.vue -->
<script setup>
defineProps({
  label: String,
  error: String,
  type: { type: String, default: 'text' },
  required: Boolean,
});

const model = defineModel({ type: String, default: '' });

defineEmits(['blur']);
</script>

<template>
  <div class="field">
    <label v-if="label">
      {{ label }}
      <span v-if="required" class="required">*</span>
    </label>

    <input
      :type="type"
      :value="model"
      :class="{ 'has-error': error }"
      @input="model = $event.target.value"
      @blur="$emit('blur')"
    />

    <Transition name="error">
      <p v-if="error" class="error-msg">{{ error }}</p>
    </Transition>
  </div>
</template>

<style scoped>
.field { margin-bottom: 12px; }
label { display: block; margin-bottom: 4px; font-weight: 500; }
.required { color: #ef4444; }
input {
  width: 100%; padding: 8px 12px; border: 1px solid #d1d5db;
  border-radius: 4px; box-sizing: border-box; font-size: 14px;
}
input.has-error { border-color: #ef4444; background: #fef2f2; }
input:focus { outline: 2px solid #2563eb; border-color: #2563eb; }
.error-msg { color: #ef4444; font-size: 12px; margin: 4px 0 0; }

.error-enter-active, .error-leave-active { transition: opacity 0.2s; }
.error-enter-from, .error-leave-to { opacity: 0; }
</style>
```

Form ngắn gọn:

```vue
<FormField
  v-model="values.email"
  label="Email"
  required
  type="email"
  :error="errors.email"
  @blur="touch('email')"
/>
```

### 7. Production: VeeValidate + Zod

Trong project thật:

#### VeeValidate (Vue-specific)

```bash
npm install vee-validate
```

```vue
<script setup>
import { Form, Field, ErrorMessage } from 'vee-validate';

function validateEmail(value) {
  if (!value) return 'Required';
  if (!/^.+@.+$/.test(value)) return 'Invalid email';
  return true;
}

function onSubmit(values) {
  console.log(values);
}
</script>

<template>
  <Form @submit="onSubmit">
    <Field name="email" :rules="validateEmail" />
    <ErrorMessage name="email" />
    <button>Submit</button>
  </Form>
</template>
```

#### Zod (schema validation, popular với TS)

```bash
npm install zod
```

```javascript
import { z } from 'zod';

const schema = z.object({
  email: z.string().email(),
  age: z.number().min(18).max(120),
  password: z.string().min(8),
});

// Validate
const result = schema.safeParse(formData);
if (!result.success) {
  console.log(result.error.errors);
}
```

Kết hợp Zod + VeeValidate cho TS project:

```vue
<script setup>
import { useForm } from 'vee-validate';
import { toTypedSchema } from '@vee-validate/zod';
import { z } from 'zod';

const schema = toTypedSchema(z.object({
  email: z.string().email(),
  password: z.string().min(8),
}));

const { handleSubmit, errors } = useForm({ validationSchema: schema });
</script>
```

Khóa này dùng `useForm` tự build để hiểu cơ chế. Production khuyên dùng VeeValidate.

## Mô tả & Giải thích

### Quy tắc UX validation

| Khi | UX tốt |
|---|---|
| User mới mở form | Không hiển thị error |
| User typing | Không show error (giảm noise) |
| User blur field | Show error nếu có |
| User submit không hợp lệ | Show TẤT CẢ error + focus field đầu tiên có lỗi |
| User fix lỗi | Error biến mất ngay |
| API call submit thành công | Hiện thông báo success, reset form |

### Error message — Viết thế nào?

❌ Tệ:
- "Invalid input"
- "Error"
- "Vui lòng nhập đúng format"

✅ Tốt:
- "Email phải có dạng `abc@xyz.com`"
- "Mật khẩu cần ít nhất 8 ký tự"
- "Số điện thoại 10 chữ số bắt đầu bằng 0"

Cụ thể + có ví dụ + bằng ngôn ngữ user.

### Async validation pitfall

```javascript
// ❌ Race condition
async function check(email) {
  emailError.value = await isEmailAvailable(email);
}
```

Nếu user gõ "a@b.c" rồi nhanh chóng đổi thành "x@y.z":
- Request 1 (a@b.c) đang chờ.
- Request 2 (x@y.z) finish trước.
- emailError = kết quả x@y.z (chính xác).
- Request 1 finish sau → emailError = kết quả a@b.c (cũ, sai!).

Cách fix:

```javascript
let currentRequestId = 0;

async function check(email) {
  const id = ++currentRequestId;
  const error = await isEmailAvailable(email);
  if (id !== currentRequestId) return;   // ignore outdated
  emailError.value = error;
}
```

Hoặc dùng AbortController.

## Code mẫu

Tạo các file:

### `src/utils/validators.js`

```javascript
export const required = (value) =>
  value && String(value).trim() ? '' : 'Trường này bắt buộc';

export const email = (value) =>
  !value || /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value) ? '' : 'Email không hợp lệ';

export const minLength = (min) => (value) =>
  !value || value.length >= min ? '' : `Tối thiểu ${min} ký tự`;

export const maxLength = (max) => (value) =>
  !value || value.length <= max ? '' : `Tối đa ${max} ký tự`;

export const minValue = (min) => (value) =>
  value === '' || value === null || Number(value) >= min ? '' : `Giá trị tối thiểu là ${min}`;

export const maxValue = (max) => (value) =>
  value === '' || value === null || Number(value) <= max ? '' : `Giá trị tối đa là ${max}`;

export const pattern = (regex, message) => (value) =>
  !value || regex.test(value) ? '' : message;

export const phone = pattern(/^0\d{9}$/, 'SĐT cần 10 số, bắt đầu bằng 0');

export const url = pattern(
  /^https?:\/\/.+/,
  'URL phải bắt đầu bằng http:// hoặc https://'
);

export const sameAs = (refValue, message = 'Không khớp') => (value) =>
  value === refValue ? '' : message;

export function validate(value, validators) {
  for (const v of validators) {
    const error = v(value);
    if (error) return error;
  }
  return '';
}
```

### `src/composables/useForm.js`

```javascript
import { ref, computed, reactive } from 'vue';

export function useForm(initialValues, rules) {
  const values = reactive({ ...initialValues });
  const touched = reactive(
    Object.fromEntries(Object.keys(initialValues).map(k => [k, false]))
  );
  const submitted = ref(false);
  const submitting = ref(false);

  const errors = computed(() => {
    const result = {};
    for (const [field, validators] of Object.entries(rules)) {
      const value = values[field];
      for (const validator of validators) {
        const err = validator(value, values);
        if (err) {
          result[field] = err;
          break;
        }
      }
    }
    return result;
  });

  const visibleErrors = computed(() => {
    const result = {};
    for (const field in errors.value) {
      if (touched[field] || submitted.value) {
        result[field] = errors.value[field];
      }
    }
    return result;
  });

  const isValid = computed(() => Object.keys(errors.value).length === 0);

  function touch(field) {
    touched[field] = true;
  }

  function touchAll() {
    Object.keys(touched).forEach(k => touched[k] = true);
  }

  function reset() {
    Object.assign(values, initialValues);
    Object.keys(touched).forEach(k => touched[k] = false);
    submitted.value = false;
  }

  async function handleSubmit(onSuccess) {
    submitted.value = true;
    touchAll();

    if (!isValid.value) return false;

    submitting.value = true;
    try {
      await onSuccess({ ...values });
      return true;
    } finally {
      submitting.value = false;
    }
  }

  return {
    values,
    errors: visibleErrors,
    rawErrors: errors,
    isValid,
    submitted,
    submitting,
    touch,
    touchAll,
    reset,
    handleSubmit,
  };
}
```

### `src/components/FormField.vue`

```vue
<script setup>
defineProps({
  label: String,
  error: String,
  type: { type: String, default: 'text' },
  required: Boolean,
  placeholder: String,
  disabled: Boolean,
});

const model = defineModel({ default: '' });
const emit = defineEmits(['blur']);
</script>

<template>
  <div class="field">
    <label v-if="label">
      {{ label }}
      <span v-if="required" class="required">*</span>
    </label>

    <input
      v-if="type !== 'textarea'"
      :type="type"
      :value="model"
      :placeholder="placeholder"
      :disabled="disabled"
      :class="{ 'has-error': error }"
      @input="model = $event.target.value"
      @blur="emit('blur')"
    />
    <textarea
      v-else
      :value="model"
      :placeholder="placeholder"
      :disabled="disabled"
      :class="{ 'has-error': error }"
      @input="model = $event.target.value"
      @blur="emit('blur')"
      rows="4"
    />

    <Transition name="fade">
      <p v-if="error" class="error-msg">{{ error }}</p>
    </Transition>
  </div>
</template>

<style scoped>
.field { margin-bottom: 12px; }
label { display: block; margin-bottom: 4px; font-weight: 500; font-size: 14px; }
.required { color: #ef4444; }
input, textarea {
  width: 100%; padding: 8px 12px; border: 1px solid #d1d5db;
  border-radius: 4px; box-sizing: border-box; font-size: 14px;
  font-family: inherit;
}
input.has-error, textarea.has-error { border-color: #ef4444; background: #fef2f2; }
input:focus, textarea:focus { outline: 2px solid #2563eb; border-color: #2563eb; }
.error-msg { color: #ef4444; font-size: 12px; margin: 4px 0 0; }
.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
```

### `src/App.vue` — Demo signup form

```vue
<script setup>
import { useForm } from './composables/useForm';
import { required, email, minLength, maxLength, phone, pattern, sameAs } from './utils/validators';
import FormField from './components/FormField.vue';

const {
  values, errors, isValid, submitted, submitting,
  touch, handleSubmit, reset
} = useForm(
  {
    fullName: '',
    email: '',
    phone: '',
    password: '',
    confirmPassword: '',
    bio: '',
  },
  {
    fullName: [required, minLength(2), maxLength(50)],
    email: [required, email],
    phone: [required, phone],
    password: [
      required,
      minLength(8),
      pattern(/[A-Z]/, 'Cần ít nhất 1 chữ HOA'),
      pattern(/[0-9]/, 'Cần ít nhất 1 số'),
    ],
    confirmPassword: [
      required,
      (value, allValues) => value === allValues.password ? '' : 'Mật khẩu không khớp',
    ],
    bio: [maxLength(200)],
  }
);

async function onSubmit() {
  const success = await handleSubmit(async (data) => {
    // Giả lập API call
    await new Promise(r => setTimeout(r, 1500));
    alert('Đăng ký thành công!\n' + JSON.stringify(data, null, 2));
    reset();
  });

  if (!success) {
    // Scroll lên đầu form lỗi đầu tiên
    const firstError = document.querySelector('.has-error');
    firstError?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    firstError?.focus();
  }
}
</script>

<template>
  <main>
    <h1>📝 Đăng ký tài khoản</h1>

    <form @submit.prevent="onSubmit" :class="{ submitted }">
      <FormField
        v-model="values.fullName"
        label="Họ và tên"
        required
        placeholder="Nguyễn Văn A"
        :error="errors.fullName"
        @blur="touch('fullName')"
      />

      <FormField
        v-model="values.email"
        label="Email"
        type="email"
        required
        placeholder="abc@example.com"
        :error="errors.email"
        @blur="touch('email')"
      />

      <FormField
        v-model="values.phone"
        label="Số điện thoại"
        required
        placeholder="0901234567"
        :error="errors.phone"
        @blur="touch('phone')"
      />

      <FormField
        v-model="values.password"
        label="Mật khẩu"
        type="password"
        required
        placeholder="Ít nhất 8 ký tự, có HOA và số"
        :error="errors.password"
        @blur="touch('password')"
      />

      <FormField
        v-model="values.confirmPassword"
        label="Nhập lại mật khẩu"
        type="password"
        required
        :error="errors.confirmPassword"
        @blur="touch('confirmPassword')"
      />

      <FormField
        v-model="values.bio"
        label="Giới thiệu (tối đa 200 ký tự)"
        type="textarea"
        placeholder="Vài dòng về bạn..."
        :error="errors.bio"
        @blur="touch('bio')"
      />

      <p>Còn {{ 200 - values.bio.length }} ký tự</p>

      <div class="actions">
        <button type="button" @click="reset" :disabled="submitting">
          Reset
        </button>
        <button
          type="submit"
          :disabled="submitted && !isValid || submitting"
          class="primary"
        >
          <span v-if="submitting">⏳ Đang xử lý...</span>
          <span v-else>Đăng ký</span>
        </button>
      </div>

      <!-- Debug -->
      <details>
        <summary>Debug (xem form state)</summary>
        <pre>{{ { isValid, submitted, values, errors } }}</pre>
      </details>
    </form>
  </main>
</template>

<style scoped>
main { max-width: 500px; margin: 0 auto; padding: 24px; font-family: system-ui, sans-serif; }
.actions { display: flex; gap: 8px; margin-top: 16px; }
button {
  padding: 10px 20px; border: 1px solid #d1d5db; background: white;
  border-radius: 4px; cursor: pointer; font-size: 14px;
}
button.primary { background: #2563eb; color: white; border-color: #2563eb; flex: 1; }
button.primary:disabled { background: #9ca3af; border-color: #9ca3af; cursor: not-allowed; }
details { margin-top: 24px; font-size: 12px; }
pre { background: #f3f4f6; padding: 12px; border-radius: 4px; }
</style>
```

## Thực hành

### Bài 1 — Warm-up: Newsletter form (~15 phút)

Tạo form 1 field email với validation và submit giả lập:

- Email required + format.
- Show error after blur.
- Submit button disabled khi !isValid.
- Submit → loading 2s → "Đăng ký nhận tin thành công!".

### Bài 2 — Bài chính: Multi-step Wizard với validation (~50 phút)

Tạo `RegistrationWizard.vue` với 3 bước, mỗi bước validate riêng:

**Step 1: Account**
- email (required, email format)
- password (required, min 8, có HOA + số)
- confirmPassword (required, match password)

**Step 2: Profile**
- fullName (required)
- birthYear (required, 1950-2010)
- phone (required, format VN)

**Step 3: Preferences**
- agreeTerms (required = true)
- newsletter (optional boolean)

Logic:
- Button "Next" disabled nếu bước hiện tại invalid.
- "Back" giữ data đã nhập.
- "Submit" cuối → gửi tất cả data.
- Progress bar hiện tiến trình.

Dùng `useForm` cho mỗi step, hoặc 1 form với "step-aware validation".

### Bài 3 — Thử thách: Async validation (optional)

Thêm async check cho email — giả lập API:

```javascript
async function isEmailTaken(email) {
  await new Promise(r => setTimeout(r, 800));
  return ['admin@vhec.vn', 'test@example.com'].includes(email);
}
```

- Sau khi email valid format, debounce 500ms rồi check.
- Hiện "⏳ Đang kiểm tra..." trong khi check.
- Show error "Email đã được sử dụng" nếu taken.
- Handle race condition.

## Tự kiểm tra

- [ ] Tôi viết được validator function thuần.
- [ ] Tôi compose nhiều validator cho 1 field.
- [ ] Tôi chỉ hiện error sau khi user blur hoặc submit.
- [ ] Tôi tạo composable `useForm` để reuse logic form.
- [ ] Tôi tạo component `FormField` reusable.
- [ ] Tôi disable submit button khi form invalid.
- [ ] Tôi xử lý cross-field validation (confirm password).
- [ ] Tôi nắm được VeeValidate + Zod cho production.

## Kết thúc Giai đoạn 7 🎉

Bạn vừa hoàn thành 1 trong những GĐ quan trọng nhất:

- **Component composition** với props/emit/slot.
- **Dependency injection** với provide/inject.
- **Reusable logic** với composable.
- **Performance** với async component.
- **Form handling** với validation đầy đủ.

→ Bạn đã có **toàn bộ kỹ năng để build 1 Vue app trung bình** (login, dashboard, list/detail, form). Còn thiếu routing (GĐ8) và state global (GĐ9).

**Bước kế** — [Giai đoạn 8: Vue Router](../08-routing-voi-vue-router/). Học cách điều hướng giữa các page mà không reload — biến app từ "1 trang to" thành "multi-page SPA".

## Tham khảo

- VeeValidate: <https://vee-validate.logaretm.com/>
- Zod: <https://zod.dev/>
- Vuelidate (alternative): <https://vuelidate-next.netlify.app/>

---

⬅ [Bài 6: Async component](./06-async-component-va-suspense.md) &nbsp;|&nbsp; ➡ [Giai đoạn 8 — Vue Router](../08-routing-voi-vue-router/01-cai-dat-vue-router.md)
