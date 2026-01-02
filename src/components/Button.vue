<template>
    <button 
        :type="type" 
        :class="buttonClasses"
    >
        <slot></slot>
    </button>
</template>
    
<script setup>
import { computed } from 'vue';

const props = defineProps({
    type: {
        type: String,
        default: 'button',
    },
    class: {
        type: String,
        default: '',
    },
});

const buttonClasses = computed(() => {
    const defaultClasses = 'w-[340px] h-[40px] px-5 py-2.5 rounded bg-[#FFCE22] hover:bg-[#FFD84D] hover:cursor-pointer flex items-center justify-center gap-2.5 transition-colors';
    return `${defaultClasses} ${props.class}`;
});
</script>
    