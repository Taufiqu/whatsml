<script setup>
import { computed } from 'vue'
import DefaultLayout from '@/Layouts/Default/DefaultLayout.vue'
import { useForm } from '@inertiajs/vue3'

defineOptions({ layout: DefaultLayout })

const props = defineProps({
  contact_page: {
    type: Object,
    default: () => ({})
  }
})

const contact_page = computed(() => props.contact_page ?? {})

const infoCards = computed(() => {
  const cp = contact_page.value

  return [
    {
      key: 'feature_one',
      icon: cp.feature_one_icon,
      title: cp.feature_one_title,
      description: cp.feature_one_description,
      sanitize: true
    },
    {
      key: 'feature_two',
      icon: cp.feature_two_icon,
      title: cp.feature_two_title,
      description: cp.feature_two_description,
      sanitize: false
    },
    {
      key: 'feature_three',
      icon: cp.feature_three_icon,
      title: cp.feature_three_title,
      description: cp.feature_three_description,
      sanitize: true
    }
  ].filter(card => card.title || card.description)
})

const heroTitle = computed(() => contact_page.value.title || 'Contact Us')

const contactSummary = computed(() => {
  const cp = contact_page.value

  return (
    cp.summary ||
    cp.feature_one_description ||
    cp.feature_two_description ||
    cp.feature_three_description ||
    'We would love to hear from you. Share your questions and our team will respond shortly.'
  )
})

const origin = typeof window === 'undefined' ? '' : window.location.origin

const mapUrl = computed(() => {
  const location = contact_page.value.map_location?.trim()

  if (!location) {
    return ''
  }

  const params = new URLSearchParams({
    width: '600',
    height: '400',
    hl: 'en',
    q: location,
    t: '',
    z: '12',
    ie: 'UTF8',
    iwloc: 'B',
    output: 'embed'
  })

  if (origin) {
    params.append('origin', origin)
  }

  return `https://maps.google.com/maps?${params.toString()}`
})

const form = useForm({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const submit = () => {
  form.post('/contact-us', {
    preserveScroll: true,
    onSuccess: () => {
      form.reset()
    }
  })
}
</script>

<template>
  <div class="flex flex-col bg-slate-50">
    <section class="relative overflow-hidden bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-900 text-white">
      <div class="absolute inset-0 opacity-20">
        <div class="absolute -left-24 top-10 h-48 w-48 rounded-full bg-indigo-500 blur-3xl"></div>
        <div class="absolute bottom-0 right-10 h-56 w-56 rounded-full bg-fuchsia-500 blur-3xl"></div>
      </div>
      <div class="relative mx-auto flex max-w-6xl flex-col gap-10 px-6 py-20 lg:flex-row lg:items-center lg:gap-16 lg:py-28">
        <div class="max-w-2xl">
          <span class="inline-flex items-center rounded-full border border-white/20 bg-white/10 px-4 py-2 text-sm font-medium uppercase tracking-wide text-white/80">
            Let's talk
          </span>
          <h1 class="mt-6 text-4xl font-semibold leading-tight text-white sm:text-5xl">
            {{ heroTitle }}
          </h1>
          <p class="mt-6 text-lg text-white/70">
            {{ contactSummary }}
          </p>
          <div v-if="infoCards.length" class="mt-10 grid gap-4 sm:grid-cols-2">
            <div
              v-for="card in infoCards"
              :key="`hero-${card.key}`"
              class="flex items-center gap-4 rounded-2xl border border-white/10 bg-white/10 px-5 py-4 backdrop-blur"
            >
              <div
                class="flex h-12 w-12 items-center justify-center rounded-xl bg-white/20"
                v-if="card.icon"
              >
                <img
                  v-if="card.sanitize"
                  :src="sanitizeHtml(card.icon)"
                  alt=""
                  class="h-8 w-8 object-contain"
                />
                <img
                  v-else
                  :src="card.icon"
                  alt=""
                  class="h-8 w-8 object-contain"
                />
              </div>
              <div>
                <h3 class="text-base font-semibold text-white">{{ card.title }}</h3>
                <p class="text-sm text-white/70">{{ card.description }}</p>
              </div>
            </div>
          </div>
        </div>
        <div
          v-if="mapUrl"
          class="flex-1 overflow-hidden rounded-3xl border border-white/10 bg-white/5 shadow-2xl shadow-slate-950/40"
        >
          <iframe
            :src="mapUrl"
            class="h-[380px] w-full"
            allowfullscreen
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>
      </div>
    </section>

    <section class="-mt-14 px-6 pb-8">
      <div
        v-if="infoCards.length"
        class="mx-auto grid max-w-5xl gap-6 sm:grid-cols-2 lg:grid-cols-3"
      >
        <div
          v-for="card in infoCards"
          :key="card.key"
          class="rounded-3xl border border-slate-200 bg-white p-6 shadow-xl shadow-slate-900/5"
        >
          <div class="flex h-12 w-12 items-center justify-center rounded-xl bg-indigo-50">
            <img
              v-if="card.icon && card.sanitize"
              :src="sanitizeHtml(card.icon)"
              alt=""
              class="h-7 w-7 object-contain"
            />
            <img
              v-else-if="card.icon"
              :src="card.icon"
              alt=""
              class="h-7 w-7 object-contain"
            />
            <span v-else class="text-lg font-semibold text-indigo-500">•</span>
          </div>
          <h3 class="mt-5 text-lg font-semibold text-slate-900">{{ card.title }}</h3>
          <p class="mt-2 text-sm leading-relaxed text-slate-600">{{ card.description }}</p>
        </div>
      </div>
    </section>

    <section class="px-6 pb-24 lg:pb-32">
      <div class="mx-auto grid max-w-6xl gap-12 lg:grid-cols-[1.15fr,1.85fr] lg:items-start">
        <div class="space-y-10">
          <div class="rounded-3xl border border-slate-200 bg-white p-8 shadow-xl shadow-slate-900/5">
            <h2 class="text-2xl font-semibold text-slate-900">We are here to help</h2>
            <p class="mt-4 text-base leading-relaxed text-slate-600">
              {{ contactSummary }}
            </p>
            <div v-if="infoCards.length" class="mt-6 space-y-5">
              <div
                v-for="card in infoCards"
                :key="`details-${card.key}`"
                class="flex gap-4 rounded-2xl border border-slate-100 bg-slate-50/80 p-4"
              >
                <div
                  class="flex h-12 w-12 items-center justify-center rounded-xl bg-white"
                  v-if="card.icon"
                >
                  <img
                    v-if="card.sanitize"
                    :src="sanitizeHtml(card.icon)"
                    alt=""
                    class="h-8 w-8 object-contain"
                  />
                  <img
                    v-else
                    :src="card.icon"
                    alt=""
                    class="h-8 w-8 object-contain"
                  />
                </div>
                <div>
                  <h3 class="text-base font-semibold text-slate-900">{{ card.title }}</h3>
                  <p class="mt-1 text-sm text-slate-600">{{ card.description }}</p>
                </div>
              </div>
            </div>
          </div>

          <div
            v-if="mapUrl"
            class="overflow-hidden rounded-3xl border border-slate-200 shadow-xl shadow-slate-900/5"
          >
            <iframe
              :src="mapUrl"
              class="h-80 w-full"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <div class="rounded-3xl border border-slate-200 bg-white p-8 shadow-xl shadow-slate-900/5">
          <div class="mb-8 space-y-3 text-center lg:text-left">
            <h2 class="text-3xl font-semibold text-slate-900">
              {{ contact_page.form_title || 'Send us a message' }}
            </h2>
            <p class="text-sm text-slate-600">
              Fill out the form and we will respond as soon as possible.
            </p>
          </div>

          <form @submit.prevent="submit" class="space-y-6">
            <div v-if="form.recentlySuccessful" class="rounded-xl border border-emerald-100 bg-emerald-50 p-4 text-sm text-emerald-700">
              Thanks for reaching out! We received your message.
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium text-slate-700">{{ trans('Name') }}*</label>
              <input
                type="text"
                v-model="form.name"
                required
                placeholder="Jane Doe"
                :class="[
                  'h-12 w-full rounded-xl border bg-white px-4 text-sm outline-none transition focus:ring-4 focus:ring-indigo-100',
                  form.errors.name ? 'border-red-500' : 'border-slate-200'
                ]"
              />
              <p v-if="form.errors.name" class="text-xs text-red-500">{{ form.errors.name }}</p>
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium text-slate-700">{{ trans('Email') }}*</label>
              <input
                type="email"
                v-model="form.email"
                required
                placeholder="you@example.com"
                :class="[
                  'h-12 w-full rounded-xl border bg-white px-4 text-sm outline-none transition focus:ring-4 focus:ring-indigo-100',
                  form.errors.email ? 'border-red-500' : 'border-slate-200'
                ]"
              />
              <p v-if="form.errors.email" class="text-xs text-red-500">{{ form.errors.email }}</p>
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium text-slate-700">{{ trans('Subject') }}*</label>
              <input
                type="text"
                v-model="form.subject"
                required
                placeholder="I would like to know about..."
                :class="[
                  'h-12 w-full rounded-xl border bg-white px-4 text-sm outline-none transition focus:ring-4 focus:ring-indigo-100',
                  form.errors.subject ? 'border-red-500' : 'border-slate-200'
                ]"
              />
              <p v-if="form.errors.subject" class="text-xs text-red-500">{{ form.errors.subject }}</p>
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium text-slate-700">{{ trans('Message') }}*</label>
              <textarea
                v-model="form.message"
                required
                rows="5"
                placeholder="Write your message here..."
                :class="[
                  'w-full rounded-xl border bg-white px-4 py-3 text-sm outline-none transition focus:ring-4 focus:ring-indigo-100',
                  form.errors.message ? 'border-red-500' : 'border-slate-200'
                ]"
              ></textarea>
              <p v-if="form.errors.message" class="text-xs text-red-500">{{ form.errors.message }}</p>
            </div>

            <button
              type="submit"
              class="flex w-full items-center justify-center rounded-xl bg-gradient-to-r from-indigo-600 via-indigo-500 to-violet-500 py-3 text-sm font-semibold text-white shadow-lg shadow-indigo-500/30 transition hover:shadow-indigo-500/40 focus:outline-none focus:ring-4 focus:ring-indigo-200 disabled:cursor-not-allowed disabled:opacity-60"
              :disabled="form.processing"
            >
              <span v-if="!form.processing">
                {{ contact_page.form_button_text || 'Send Message' }}
              </span>
              <span v-else class="flex items-center gap-2">
                <svg
                  class="h-4 w-4 animate-spin"
                  viewBox="0 0 24 24"
                  fill="none"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <circle
                    class="opacity-25"
                    cx="12"
                    cy="12"
                    r="10"
                    stroke="currentColor"
                    stroke-width="4"
                  ></circle>
                  <path
                    class="opacity-75"
                    fill="currentColor"
                    d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"
                  ></path>
                </svg>
                {{ trans('Sending') }}
              </span>
            </button>
          </form>
        </div>
      </div>
    </section>
  </div>
</template>
