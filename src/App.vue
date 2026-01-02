<script setup>
import { ref, computed } from 'vue';
import Button from './components/Button.vue';
import Modal from './components/Modal.vue';
import ListItem from './components/ListItem.vue';

const showModal = ref(false);

const pagesList = ref([
    { id: 1, name: 'Page 1', checked: false },
    { id: 2, name: 'Page 2', checked: false },
    { id: 3, name: 'Page 3', checked: false },
    { id: 4, name: 'Page 4', checked: false },
    { id: 5, name: 'Page 5', checked: false },
    { id: 6, name: 'Page 6', checked: false },
    { id: 7, name: 'Page 7', checked: false },
    { id: 8, name: 'Page 8', checked: false },
    { id: 9, name: 'Page 9', checked: false },
    { id: 10, name: 'Page 10', checked: false },
    { id: 11, name: 'Page 11', checked: false },
    { id: 12, name: 'Page 12', checked: false },
    { id: 13, name: 'Page 13', checked: false },
    { id: 14, name: 'Page 14', checked: false },
    { id: 15, name: 'Page 15', checked: false },
]);

const allPagesChecked = computed({
    get() {
        return pagesList.value.every(page => page.checked);
    },
    set(value) {
        pagesList.value.forEach(page => {
            page.checked = value;
        });
    }
});

const handleDone = () => {
    showModal.value = false;
    const selectedPages = pagesList.value.filter(page => page.checked);
    console.log('Selected pages:', selectedPages);
};
</script>

<template>
    <div class="min-h-screen bg-gray-100 flex items-center justify-center p-4">
        <Button @click="showModal = true">Open Modal</Button>

        <Modal v-model="showModal">
            <ListItem 
                :checked="allPagesChecked" 
                @update:checked="allPagesChecked = $event"
            >
                All pages
            </ListItem>

            <div class="h-px bg-gray-200 my-2"></div>

            <div class="max-h-[300px] overflow-y-auto scrollbar-hide">
                <ListItem 
                    v-for="page in pagesList"
                    :key="page.id"
                    :checked="page.checked"
                    @update:checked="page.checked = $event"
                >
                    {{ page.name }}
                </ListItem>
            </div>

            <div class="mt-6">
                <Button @click="handleDone" class="w-full">
                    Done
                </Button>
            </div>
        </Modal>
    </div>
</template>

<style scoped></style>

