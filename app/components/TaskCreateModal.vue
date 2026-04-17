<template>
  <UModal
    v-model:open="localOpen"
    scrollable
    :ui="{
      content:
        'p-0 ring-0 bg-transparent shadow-none w-[94vw] ' +
        'sm:max-w-[680px] md:max-w-[760px]',
      overlay: 'bg-slate-900/30 backdrop-blur-sm',
    }"
  >
    <template #content>
      <div class="scrollbar-sky max-h-[85vh] w-full overflow-y-auto">
        <UCard
          class="w-full rounded-lg border border-sky-200 bg-white/95"
          :ui="{
            body: 'flex flex-col gap-4',
            footer: 'mt-4',
            root:
              'p-0 bg-transparent shadow-none ring-0 rounded-none ' +
              'data-[state=open]:animate-[scale-in_100ms_ease-out] ' +
              'data-[state=closed]:animate-[scale-out_100ms_ease-in] ' +
              'origin-(--reka-popover-content-transform-origin) ' +
              'focus:outline-none pointer-events-auto',
          }"
        >
          <template #header>
            <div class="flex items-start justify-between gap-3">
              <div class="space-y-1 sm:space-y-2">
                <p :class="headerTagClass">Новая задача</p>
                <h2 :class="headerTitleClass">Создание карточки</h2>
                <p
                  v-if="projectName"
                  class="text-slate-600"
                  :class="bodyTextClass"
                >
                  {{ projectName }}
                </p>
              </div>
              <UButton
                variant="ghost"
                color="neutral"
                icon="i-heroicons-x-mark"
                aria-label="Закрыть"
                :class="dangerButtonClass"
                @click="close"
              />
            </div>
          </template>

          <div class="grid gap-4">
            <UFormField label="Название" :ui="fieldUi" class="w-full">
              <UInput
                v-model.trim="form.title"
                placeholder="Название задачи"
                autofocus
                :ui="inputUi"
                @keydown.enter.prevent="submit"
              />
            </UFormField>
            <UFormField label="Описание" :ui="fieldUi" class="w-full">
              <UTextarea
                v-model.trim="form.description"
                placeholder="Описание задачи"
                :rows="3"
                class="min-h-[96px]"
                :ui="textareaUi"
              />
            </UFormField>
            <div class="grid gap-3 sm:grid-cols-2">
              <UFormField label="Исполнитель" :ui="fieldUi" class="w-full">
                <USelectMenu
                  :items="assigneeOptions"
                  :model-value="form.assigneeId"
                  value-key="value"
                  label-key="label"
                  placeholder="Без исполнителя"
                  class="w-full"
                  :ui="selectUi"
                  @update:model-value="onAssignee"
                />
              </UFormField>
              <UFormField label="Дедлайн" :ui="fieldUi" class="w-full">
                <UInput
                  v-model="form.dueDate"
                  type="date"
                  :ui="inputUi"
                />
              </UFormField>
              <UFormField label="Приоритет" :ui="fieldUi" class="w-full">
                <USelectMenu
                  :items="priorityOptions"
                  :model-value="form.priority"
                  value-key="value"
                  label-key="label"
                  class="w-full"
                  :ui="selectUi"
                  @update:model-value="onPriority"
                />
              </UFormField>
              <UFormField label="Статус" :ui="fieldUi" class="w-full">
                <USelectMenu
                  :items="statusOptions"
                  :model-value="form.status"
                  value-key="value"
                  label-key="label"
                  class="w-full"
                  :ui="selectUi"
                  @update:model-value="onStatus"
                />
              </UFormField>
            </div>

            <p
              v-if="error"
              class="rounded-2xl border border-rose-200 bg-rose-50/80 px-3 py-2 text-rose-700"
              :class="bodyTextClass"
            >
              {{ error }}
            </p>
          </div>

          <template #footer>
            <div
              class="grid w-full grid-cols-1 gap-3 sm:grid-cols-2"
            >
              <UButton
                :class="[baseButtonClass, dangerButtonClass]"
                variant="ghost"
                color="neutral"
                icon="i-heroicons-x-mark"
                leading
                block
                title="Отменить создание и закрыть окно"
                :disabled="loading"
                @click="close"
              >
                Отмена
              </UButton>
              <UButton
                :class="[baseButtonClass, primaryButtonClass]"
                variant="ghost"
                color="neutral"
                icon="i-heroicons-plus"
                leading
                block
                title="Создать задачу"
                :loading="loading"
                :disabled="loading || !form.title?.trim()"
                @click="submit"
              >
                Создать задачу
              </UButton>
            </div>
          </template>
        </UCard>
      </div>
    </template>
  </UModal>
</template>

<script setup lang="ts">
type TaskStatus = "TODO" | "IN_PROGRESS" | "REVIEW" | "DONE";
type TaskPriority = "LOW" | "MEDIUM" | "HIGH" | "URGENT";

type CreateTaskForm = {
  title: string;
  description: string;
  assigneeId: string;
  dueDate: string;
  priority: TaskPriority;
  status: TaskStatus;
};

type SelectOption = { label: string; value: string };

const NO_ASSIGNEE_VALUE = "__none__";

const props = defineProps<{
  modelValue: boolean;
  form: CreateTaskForm;
  assigneeOptions: SelectOption[];
  priorityOptions: SelectOption[];
  statusOptions: SelectOption[];
  loading: boolean;
  error?: string | null;
  projectName?: string | null;
}>();

const emit = defineEmits<{
  "update:modelValue": [value: boolean];
  submit: [];
  close: [];
}>();

const localOpen = computed({
  get: () => props.modelValue,
  set: (value: boolean) => emit("update:modelValue", value),
});

const close = () => {
  emit("update:modelValue", false);
  emit("close");
};

const submit = () => {
  if (props.loading) return;
  if (!props.form.title?.trim()) return;
  emit("submit");
};

const onAssignee = (value: unknown) => {
  props.form.assigneeId =
    typeof value === "string" ? value : NO_ASSIGNEE_VALUE;
};

const onPriority = (value: unknown) => {
  if (typeof value === "string") {
    props.form.priority = value as TaskPriority;
  }
};

const onStatus = (value: unknown) => {
  if (typeof value === "string") {
    props.form.status = value as TaskStatus;
  }
};

const bodyTextClass =
  "text-[5px] 4xs:text-[6px] 3xs:text-[7px] 2xs:text-[9px] xs:text-[10px] sm:text-[11px] md:text-xs lg:text-sm 2xl:text-base 3xl:text-lg/8 4xl:text-2xl/10 5xl:text-3xl/12";

const headerTagClass = `uppercase tracking-[0.3em] text-slate-600 ${bodyTextClass}`;

const headerTitleClass =
  "text-[7px] 4xs:text-[8px] 3xs:text-[9px] 2xs:text-[10px] xs:text-[11px] sm:text-sm md:text-md lg:text-md 2xl:text-lg 3xl:text-lg/6 4xl:text-2xl/8 5xl:text-3xl/10 font-semibold text-slate-900";

const baseButtonClass = `rounded-full border cursor-pointer py-2.5 font-bold text-slate-900 transition duration-200 ease-out hover:-translate-y-0.5 ${bodyTextClass}`;

const primaryButtonClass =
  "border-sky-200/60 border-sky-100 bg-white shadow-lg shadow-sky-100/70 -translate-y-0.5 hover:bg-blue-400 active:bg-blue-500 cursor-pointer";

const dangerButtonClass =
  "font-bold text-slate-900 border-pink-200/60 border-pink-100 bg-white shadow-lg shadow-pink-100/70 -translate-y-0.5 hover:bg-rose-400 active:bg-rose-500 cursor-pointer";

const inputUi = {
  base: `w-full bg-white/90 border border-sky-200 text-slate-900 placeholder:text-slate-900/50 focus:border-sky-400 ring-0 ring-transparent focus:ring-0 focus-visible:ring-0 focus-visible:ring-transparent ${bodyTextClass}`,
};

const textareaUi = {
  base: `w-full bg-white/90 border border-sky-200 text-slate-900 placeholder:text-slate-900/50 focus:border-sky-400 ring-0 ring-transparent focus:ring-0 focus-visible:ring-0 focus-visible:ring-transparent ${bodyTextClass}`,
};

const selectUi = {
  base: `w-full bg-white border border-sky-200 text-slate-900 focus:border-sky-400 ring-0 ring-transparent focus:ring-0 focus-visible:ring-0 focus-visible:ring-transparent ${bodyTextClass}`,
  content: "rounded-xl border border-sky-200 bg-white shadow-lg text-slate-900",
  viewport: "p-1.5 scrollbar-sky",
  item: `px-3 py-2 rounded-md cursor-pointer transition-colors text-slate-700 data-highlighted:bg-sky-400 data-highlighted:text-white hover:bg-sky-400 hover:text-white ${bodyTextClass}`,
  itemLabel: "truncate",
  itemDescription: "text-slate-500",
};

const fieldUi = {
  label: `text-slate-900 font-medium ${bodyTextClass}`,
};
</script>
