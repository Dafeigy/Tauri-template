<script setup lang="ts">
import { Settings, ArrowLeft, Edit, Trash, Save, RotateCcw } from 'lucide-vue-next';
import Button from '@/components/ui/button/Button.vue';
import { useRouter } from 'vue-router';
import Input from '@/components/ui/input/Input.vue';
import { ref } from 'vue';
import {
  Tooltip,
  TooltipContent,
  TooltipProvider,
  TooltipTrigger,
} from '@/components/ui/tooltip'

import AddGroupItem from '@/components/AddGroupItem.vue'
import { toast } from 'vue-sonner'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from '@/components/ui/dialog'

const isEdit = ref(true)

const router = useRouter()

const routeToHome = ()=> {
    router.push("/")
}

</script>

<template>
    <div id="container" class="w-screen h-screen flex flex-col transition-all! duration-400">
        <header class="w-full h-16 flex items-center justify-start p-4">
            <div class="flex flex-col justify-start mx-1">
                <p class="text-2xl font-bold flex justify-start items-center"><Settings class="mr-2 select-none"/>偏好与设置</p>
                <p class="text-sm text-gray-400"></p>
            </div>
        </header>
        <div class="w-[90%] mx-4 py-2 flex items-center">
            <p class="text-md text-foreground/50 select-none px-2 ">群组管理</p>
            <TooltipProvider>
                <Tooltip>
                <TooltipTrigger>
                  <Button variant="outline" size="icon-sm"  v-if="!isEdit">
                        <Save></Save>
                    </Button>
                    <Button variant="outline" size="icon-sm"  v-else>
                        <Edit></Edit>
                    </Button>
                </TooltipTrigger>
                <TooltipContent>
                    <p v-if="!isEdit">保存</p>
                    <p v-else>编辑</p>
                </TooltipContent>
                </Tooltip>
            </TooltipProvider>
            
        </div>
        <div class="w-[90%] h-76! mx-4 py-2 scroll-hidden overflow-y-auto rounded-xl" >
            <div class="flex px-4 w-full">
                
         </div>
        
        </div>
        <!-- Split -->
        <div class="w-full flex px-4 h-12 mb-1">
        <TooltipProvider>
            <Tooltip>
            <TooltipTrigger>
                <Button class="mx-1/2 " size="sm" variant="ghost" @click="routeToHome"><ArrowLeft/></Button>
            </TooltipTrigger>
            <TooltipContent>
                <p>返回</p>
            </TooltipContent>
            </Tooltip>
        </TooltipProvider>
        
        <TooltipProvider>
            <Tooltip>
            <TooltipTrigger>
                <Button class="mx-1/2 " size="sm" variant="ghost" @click="">
                    <RotateCcw class="w-4 h-4"/>
                </Button>
            </TooltipTrigger>
            <TooltipContent>
                <p>重置所有数据</p>
            </TooltipContent>
            </Tooltip>
        </TooltipProvider>
        </div>  

      
    </div>
</template>

<style>
.page-enter-active,
.page-leave-active {
  transition: all 0.15s ease-out;
}

.page-enter-from,
.page-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

::-webkit-scrollbar {
  height: 6px;
  margin: 0 12px;
}
::-webkit-scrollbar-track {
  background-color: #2a2b2d;
  border-radius: 2px;
}

::-webkit-scrollbar-thumb {
  background: #555;
  border-radius: 2px;
  transition: background-color 0.2s ease;
}

::-webkit-scrollbar-thumb:hover {
  background: #777;
}

* {  
  scrollbar-color: transparent transparent;
  transition: scrollbar-color 0.2s ease;
}
*:hover {  
  scrollbar-color: #d3d3d345 transparent;
}
</style>