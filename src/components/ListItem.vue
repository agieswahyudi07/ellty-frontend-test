<template>
    <div 
        class="flex items-center justify-between px-4 py-3 cursor-pointer select-none transition-all duration-200"
        :class="rowClasses"
        @mouseenter="isHovered = true"
        @mouseleave="isHovered = false"
        @mousedown="isPressed = true"
        @mouseup="isPressed = false"
        @click="$emit('click')"
    >
        <span class="text-base text-gray-900">
            <slot></slot>
        </span>
        <Checkbox :model-value="checked" @update:model-value="$emit('update:checked', $event)" />
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import Checkbox from './Checkbox.vue';

const isHovered = ref(false);
const isPressed = ref(false);

const props = defineProps({
    checked: {
        type: Boolean,
        default: false,
    },
});

defineEmits(['update:checked', 'click']);

const rowClasses = computed(() => {
    if (isPressed.value) {
        return 'bg-gray-100';
    } else if (isHovered.value) {
        return 'bg-gray-50';
    }
    return 'bg-white';
});
</script>
