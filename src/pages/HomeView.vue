<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import {
  Dialog,
  DialogClose,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from '@/components/ui/dialog'
import DLButton from '@/components/general/ToggleLightDarkButton.vue'
import {
  Tooltip,
  TooltipContent,
  TooltipProvider,
  TooltipTrigger,
} from '@/components/ui/tooltip'
import { toast } from 'vue-sonner'
import { Settings, Send, MessageSquareShare, BookImage, WandSparkles } from 'lucide-vue-next';

import { useRouter } from 'vue-router';
import { ref } from 'vue';

const router = useRouter();
const routeToSettings = ()=> {router.push("/settings")}
const group_to_push = ref<string[]>([])



</script>
<template>
    <div id="container" class="w-screen h-screen flex flex-col transition-all! duration-400! ease-in-out! items-center">
        <header class="w-full h-16 flex items-center justify-start p-4 mt-1">
            <div class="flex flex-col justify-start mx-1 ">
                <p class="text-2xl font-bold flex justify-start items-center text-blue-400"><MessageSquareShare class="mr-2 text-blue-400"/>App Name</p>
                <p class="text-sm text-gray-400">App description</p>
            </div>
        </header>
        <div id="user" class="w-[95%] rounded-xl h-[98vh] max-h-[calc(98vh-100px)] flex border bg-muted flex-col items-center justify-center text-7xl mt-1">
            Container
        </div>
        <div id="control" class="w-full flex px-8 h-12 absolute bottom-0 justify-start items-center">
            <TooltipProvider>
                    <Tooltip>
                    <TooltipTrigger>
                        <Button class="mx-1/2 " size="sm" variant="ghost" @click="routeToSettings"><Settings/></Button>
                    </TooltipTrigger>
                    <TooltipContent>
                        <p>设置</p>
                    </TooltipContent>
                    </Tooltip>
                </TooltipProvider>
                <DLButton></DLButton>
                <TooltipProvider>
                    <Tooltip>
                    <TooltipTrigger>
                        <!-- <SelectGroup v-model="group_to_push"></SelectGroup> -->
                    </TooltipTrigger>
                    <TooltipContent>
                        <p>选择发送对象：{{ group_to_push.length }}个</p>
                    </TooltipContent>
                    </Tooltip>
                </TooltipProvider>
        </div>
    </div>
</template>


<style scoped>

</style>