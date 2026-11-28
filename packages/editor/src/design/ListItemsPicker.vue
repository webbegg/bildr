<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import type { CommandPaletteGroup, CommandPaletteItem } from '@nuxt/ui'
import { FIELD, FIELD_RING } from '../editorUi.ts'

/** One entry of a List's Items: `value` is what `pickSource` takes (an alias, `cond`, `new:<entity>`, an `apiChoiceId`). */
export interface ListItemsOption {
  value: string
  label: string
  /** What it is, after the label: the query it reads, the API, "A collection". */
  suffix?: string
  icon: string
}
export interface ListItemsGroup {
  id: string
  label: string
  options: ListItemsOption[]
}

/**
 * The Items of a List's source: a button showing what the List repeats over, which opens a searchable popover of what it can
 * (UCommandPalette, in the data picker's look): the lists the page reads, a condition, a new query for a collection and the API
 * queries that answer many rows, each under its group. Picking emits `pick` with the option's value; the current one has a check.
 * The trigger carries the current value (`data-value`) and each row its own (`data-list-option`), so a test or an e2e reads them
 * as it read the select this replaces.
 */
const props = defineProps<{ value: string, groups: ListItemsGroup[], disabled?: boolean }>()
const emit = defineEmits<{ pick: [value: string] }>()

const open = ref(false)
const searchTerm = ref('')
watch(open, (now) => {
  if (now) searchTerm.value = ''
})

const current = computed(() => props.groups.flatMap(group => group.options).find(option => option.value === props.value))
const field = `${FIELD} ${FIELD_RING} flex w-full min-w-0 items-center gap-1.5 px-2 text-start text-default disabled:opacity-50`

function pick(value: string) {
  open.value = false
  if (value !== props.value) emit('pick', value)
}

const items = computed<CommandPaletteGroup[]>(() => props.groups.filter(group => group.options.length).map(group => ({
  id: group.id,
  label: group.label,
  items: group.options.map((option): CommandPaletteItem => ({ label: option.label, suffix: option.suffix, icon: option.icon, value: option.value, onSelect: () => pick(option.value) }))
})))

const PALETTE_UI = {
  input: '[&_input]:h-8 [&_input]:text-[12px]',
  group: 'p-1',
  label: 'px-2 pt-1.5 pb-1 text-[10px] font-semibold uppercase tracking-wide text-dimmed',
  item: 'px-2 py-1 text-[12px]',
  itemLeadingIcon: 'size-3.5',
  itemLabelSuffix: 'text-[11px] text-dimmed',
  empty: 'py-4 text-center text-[12px] text-dimmed'
}
const optionValue = (item: unknown) => (item as { value?: string }).value
</script>

<template>
  <UPopover
    v-model:open="open"
    :content="{ align: 'start', sideOffset: 4 }"
    :disabled="disabled"
  >
    <button
      type="button"
      data-testid="list-items"
      :data-value="value"
      :class="field"
      aria-label="Items"
      :disabled="disabled"
    >
      <UIcon
        v-if="current"
        :name="current.icon"
        class="size-3.5 shrink-0 text-dimmed"
      />
      <span class="min-w-0 flex-1 truncate">{{ current?.label ?? (value || 'Choose what it repeats…') }}</span>
      <UIcon
        name="i-lucide-chevrons-up-down"
        class="size-3 shrink-0 text-dimmed"
      />
    </button>
    <template #content>
      <UCommandPalette
        v-model:search-term="searchTerm"
        :groups="items"
        preserve-group-order
        size="sm"
        :ui="PALETTE_UI"
        placeholder="Search lists…"
        class="h-[min(20rem,60vh)] w-72"
        data-list-items-picker
      >
        <template #item-trailing="{ item }">
          <span
            hidden
            :data-list-option="optionValue(item)"
            :data-current="optionValue(item) === value || undefined"
          />
          <UIcon
            v-if="optionValue(item) === value"
            name="i-lucide-check"
            class="size-3.5 text-dimmed"
          />
        </template>
        <template #empty>
          Nothing to repeat over
        </template>
      </UCommandPalette>
    </template>
  </UPopover>
</template>
