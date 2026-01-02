<template>
    <label 
        class="inline-flex cursor-pointer select-none"
        @mouseenter="isHovered = true"
        @mouseleave="isHovered = false"
        @mousedown="isPressed = true"
        @mouseup="isPressed = false"
    >
        <input 
            type="checkbox" 
            :checked="modelValue"
            @change="$emit('update:modelValue', $event.target.checked)"
            class="absolute opacity-0 cursor-pointer"
        />
        <span :class="checkboxClasses">
            <CheckIcon 
                v-if="modelValue" 
                :class="checkIconClasses" 
            />
            <CheckIcon 
                v-else-if="isHovered || isPressed" 
                class="w-4 h-4 text-gray-400" 
            />
        </span>
    </label>
</template>

<script setup>
import { ref, computed } from 'vue';
import { CheckIcon } from '@heroicons/vue/24/solid';

const isHovered = ref(false);
const isPressed = ref(false);

const props = defineProps({
    modelValue: {
        type: Boolean,
        default: false,
    },
    class: {
        type: String,
        default: '',
    },
});

defineEmits(['update:modelValue']);

const checkboxClasses = computed(() => {
    const baseClasses = 'w-[25px] h-[25px] rounded-[6px] border-[1.5px] flex items-center justify-center transition-all duration-200';
    
    if (props.modelValue) {
        if (isPressed.value) {
            return `${baseClasses} bg-[#3D6FE8] border-[#3D6FE8] active:scale-95 ${props.class}`;
        } else if (isHovered.value) {
            return `${baseClasses} bg-[#4F7CFF] border-[#4F7CFF] ${props.class}`;
        } else {
            return `${baseClasses} bg-[#4F7CFF] border-[#4F7CFF] ${props.class}`;
        }
    } else {
        if (isPressed.value) {
            return `${baseClasses} bg-gray-100 border-[#D1D5DB] active:scale-95 ${props.class}`;
        } else if (isHovered.value) {
            return `${baseClasses} bg-gray-50 border-[#D1D5DB] ${props.class}`;
        } else {
            return `${baseClasses} bg-white border-[#E5E7EB] ${props.class}`;
        }
    }
});

const checkIconClasses = computed(() => {
    const baseIconClasses = 'w-4 h-4 transition-all duration-200';
    
    if (isPressed.value) {
        return `${baseIconClasses} text-white scale-90`;
    }
    return `${baseIconClasses} text-white`;
});
</script>