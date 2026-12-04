<script>
import {defineComponent} from 'vue'

export default defineComponent({
  name: "default",
  setup() {
    useHead({
      script: [{src: "https://rum.benwake.co.uk/rum.js?key=ahdkzlf4xdmruniq1glg", async: true}]
    })
  }
})
</script>

<template>
  <div id="Background" class="fixed top-0 bg-linear-to-b from-neutral-950 to-neutral-800 w-screen h-screen -z-50">
    <!-- Background stuff here -->
  </div>
  <div class="relative min-h-screen flex flex-col text-white">
    <page-header/>
    <div class="relative h-fit w-full">
      <div ref="headerBlocker" v-if="!$route.meta.header" class="h-20"/>
      <div id="Content" class="">
        <slot />
      </div>
    </div>
    <div class="grow min-h-2"></div>
    <page-footer name="Louis Mayes"/>
  </div>
</template>

<style scoped>

</style>
