<template>
  <UModal
    v-model:open="localOpen"
    scrollable
    :ui="{
      content:
        'p-0 ring-0 bg-transparent shadow-none w-[94vw] ' +
        'sm:max-w-[560px] md:max-w-[640px]',
      overlay: 'bg-slate-900/30 backdrop-blur-sm',
    }"
  >
    <template #content>
      <div class="scrollbar-sky max-h-[85vh] w-full overflow-y-auto">
        <UCard
          class="w-full rounded-lg border border-sky-200 bg-white/95"
          :ui="{
            body: 'flex flex-col gap-3',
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
                <p
                  :class="headerTagClass"
                >
                  Команда проекта
                </p>
                <h2
                  :class="headerTitleClass"
                >
                  Участники
                </h2>
                <p
                  v-if="projectName"
                  :class="bodyTextClass"
                  class="text-slate-600"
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

          <div class="flex flex-col gap-2">
            <UBadge
              v-if="!loading"
              class="self-start rounded-full border border-sky-200 bg-white font-semibold text-slate-700"
              :class="bodyTextClass"
            >
              Всего: {{ members.length }}
            </UBadge>

            <div
              v-if="loading"
              class="rounded-2xl border border-dashed border-sky-200 bg-sky-50/60 px-4 py-6 text-slate-600"
              :class="bodyTextClass"
            >
              Загрузка участников...
            </div>
            <div
              v-else-if="error"
              class="rounded-2xl border border-rose-200 bg-rose-50/60 px-4 py-3 text-rose-700"
              :class="bodyTextClass"
            >
              {{ error }}
            </div>
            <div
              v-else-if="!members.length"
              class="rounded-2xl border border-dashed border-sky-200 bg-sky-50/60 px-4 py-4 text-slate-600"
              :class="bodyTextClass"
            >
              Пока участников нет.
            </div>
            <div
              v-else
              class="scrollbar-sky max-h-[60vh] min-h-[240px] space-y-2 overflow-y-auto rounded-2xl border border-sky-200/70 bg-sky-50/40 px-3 py-3 pr-3"
            >
              <div
                v-for="member in members"
                :key="member.id"
                class="flex items-center justify-between gap-3 rounded-2xl border border-sky-200 bg-white/95 px-3 py-2 shadow-sm"
              >
                <div class="flex min-w-0 flex-col">
                  <span
                    class="truncate font-semibold text-slate-900"
                    :class="bodyTextClass"
                  >
                    {{ member.name }}
                  </span>
                  <span
                    v-if="member.email"
                    class="truncate text-slate-500"
                    :class="bodyTextClass"
                  >
                    {{ member.email }}
                  </span>
                </div>
                <UBadge
                  v-if="member.role === 'OWNER'"
                  class="shrink-0 rounded-full border border-sky-200 bg-white font-semibold uppercase tracking-[0.2em] text-slate-700"
                  :class="bodyTextClass"
                >
                  Owner
                </UBadge>
                <UBadge
                  v-else
                  class="shrink-0 rounded-full border border-slate-200 bg-slate-50 font-semibold uppercase tracking-[0.2em] text-slate-600"
                  :class="bodyTextClass"
                >
                  Member
                </UBadge>
              </div>
            </div>
          </div>

          <template #footer>
            <div class="flex w-full justify-end">
              <UButton
                :class="[baseButtonClass, primaryButtonClass]"
                variant="ghost"
                color="neutral"
                icon="i-heroicons-x-mark"
                leading
                @click="close"
              >
                Закрыть
              </UButton>
            </div>
          </template>
        </UCard>
      </div>
    </template>
  </UModal>
</template>

<script setup lang="ts">
type MemberRole = "OWNER" | "MEMBER";

type MemberItem = {
  id: string;
  name: string;
  email: string;
  role: MemberRole;
};

const props = defineProps<{
  modelValue: boolean;
  projectName?: string | null;
  members: MemberItem[];
  loading: boolean;
  error?: string | null;
}>();

const emit = defineEmits<{
  "update:modelValue": [value: boolean];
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
</script>
