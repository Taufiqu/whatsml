<script setup>
import { reactive } from 'vue'

import ImageInput from '@/Components/Forms/ImageInput.vue'
import TextareaField from '@/Components/Forms/TextareaField.vue'
import SpinnerBtn from '@/Components/Dashboard/SpinnerBtn.vue'
import TextInput from '@/Components/Dashboard/TextInput.vue'
import { useOptionUpdateStore } from '@/Store/Admin/optionUpdate'

const props = defineProps(['data'])

const defaults = {
  map_location: '',
  title: '',
  summary: '',
  feature_one_icon: '',
  feature_one_title: '',
  feature_one_description: '',
  feature_two_icon: '',
  feature_two_title: '',
  feature_two_description: '',
  feature_three_icon: '',
  feature_three_title: '',
  feature_three_description: '',
  form_title: '',
  form_button_text: ''
}

const formData = reactive({ ...defaults, ...props.data })
const optionUpdate = useOptionUpdateStore()

const featureConfig = [
  { key: 'feature_one', label: 'Feature One' },
  { key: 'feature_two', label: 'Feature Two' },
  { key: 'feature_three', label: 'Feature Three' }
]
</script>

<template>
  <form
    method="POST"
    @submit.prevent="optionUpdate.submit('contact_page', formData)"
    enctype="multipart/form-data"
    class="space-y-6"
  >
    <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-lg shadow-slate-900/5 dark:border-gray-600 dark:bg-gray-900 dark:shadow-none">
      <h2 class="text-lg font-semibold text-slate-900 dark:text-slate-100">
        {{ trans('Hero & Overview') }}
      </h2>
      <p class="mt-1 text-sm text-slate-500 dark:text-slate-400">
        {{ trans('Update the headline, supporting copy, and map position for your contact page.') }}
      </p>
      <div class="mt-6 grid gap-4 md:grid-cols-2">
        <TextInput
          v-model="formData.title"
          :label="trans('Hero Title')"
          :placeholder="trans('Ready to build with WhatsML?')"
        />
        <TextInput
          v-model="formData.map_location"
          :label="trans('Map Location')"
          :placeholder="trans('City Hall, New York, NY')"
        />
      </div>
      <TextareaField
        v-model="formData.summary"
        :label="trans('Hero Summary')"
        :placeholder="trans('Share a short description that invites visitors to reach out.')"
        :attrs="{ rows: 4 }"
        class="mt-4"
      />
    </div>

    <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-lg shadow-slate-900/5 dark:border-gray-600 dark:bg-gray-900 dark:shadow-none">
      <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h2 class="text-lg font-semibold text-slate-900 dark:text-slate-100">
            {{ trans('Contact Highlights') }}
          </h2>
          <p class="text-sm text-slate-500 dark:text-slate-400">
            {{ trans('Adjust the info cards that appear beside the hero and across the page.') }}
          </p>
        </div>
      </div>

      <div class="mt-6 grid gap-5 md:grid-cols-2 xl:grid-cols-3">
        <div
          v-for="feature in featureConfig"
          :key="feature.key"
          class="flex flex-col gap-4 rounded-2xl border border-slate-100 bg-slate-50/60 p-4 dark:border-slate-700 dark:bg-slate-800/60"
        >
          <ImageInput
            :label="trans(`${feature.label} Icon`)"
            v-model="formData[`${feature.key}_icon`]"
            class="w-full"
          />
          <TextInput
            v-model="formData[`${feature.key}_title`]"
            :label="trans(`${feature.label} Title`)"
          />
          <TextInput
            v-model="formData[`${feature.key}_description`]"
            :label="trans(`${feature.label} Description`)"
          />
        </div>
      </div>
    </div>

    <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-lg shadow-slate-900/5 dark:border-gray-600 dark:bg-gray-900 dark:shadow-none">
      <h2 class="text-lg font-semibold text-slate-900 dark:text-slate-100">
        {{ trans('Form Text') }}
      </h2>
      <p class="mt-1 text-sm text-slate-500 dark:text-slate-400">
        {{ trans('Customize the title and button label displayed above the contact form.') }}
      </p>
      <div class="mt-6 grid gap-4 md:grid-cols-2">
        <TextInput
          v-model="formData.form_title"
          :label="trans('Form Title')"
          :placeholder="trans('Send us a message')"
        />
        <TextInput
          v-model="formData.form_button_text"
          :label="trans('Form Button Text')"
          :placeholder="trans('Send Message')"
        />
      </div>
    </div>

    <div class="flex justify-end">
      <SpinnerBtn :processing="optionUpdate.processing" :btn-text="trans('Save Changes')" />
    </div>
  </form>
</template>
