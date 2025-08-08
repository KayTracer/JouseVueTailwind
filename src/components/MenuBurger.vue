<script setup>
import { ref } from "vue";

let showMenu = ref(false);
</script>

<template>
  <div
    class="flex justify-between items-center px-39 border-b border-gray-300 h-16 lg:h-auto"
    :class="showMenu ? 'border-none' : ''"
  >
    <div class="mx-auto w-full flex justify-between items-center">
      <a href="www.instagram.com/kayn.tracer/">
        <img
          src="https://www.jouse.com.br/static/img/logo/jouse.svg"
          alt="Logo Jouse"
          height="30"
          width="80"
        />
      </a>

      <!-- Menu Hamburguer -->
      <div
        @click="showMenu = !showMenu"
        class="h-[3.75rem] w-[3.75rem] p-4 cursor-pointer"
      >
        <div v-if="!showMenu" class="h-px mb-2 w-4 bg-black"></div>
        <div
          v-else
          class="rotate-45 translate-y-[0.28125rem] h-px mb-2 w-4 bg-black"
        ></div>

        <div v-if="!showMenu" class="h-px mt-2 w-4 bg-black"></div>
        <div
          v-else
          class="-rotate-45 -translate-y-[0.28125rem] h-px mt-2 w-4 bg-black"
        ></div>
      </div>
    </div>
  </div>

  <!-- Menu Secundário -->
  <transition name="slide-fade">
    <div
      v-show="showMenu"
      class="bg-gray-100 border-b border-gray-300 left-0 grid-rows-[3.75rem 1fr] top-full w-full overflow-hidden"
    >
      <div
        class="flex max-w-[1200px] mx-auto justify-around lg:my-2 lg:flex-row lg:gap-4"
      >
        <!-- Camisa -->
        <a
          class="flex items-center justify-between gap-4 border-b border-gray-300 p-6 transition duration-300 hover:bg-white lg:rounded-2xl lg:border-0 lg:p-4"
          href="#"
        >
          <div class="flex items-center gap-4">
            <img
              src="https://www.jouse.com.br/static/img/product/camiseta/icon.svg"
              alt="Camisetas"
              width="24"
            />

            <div>
              <p class="font-bold">Camiseta</p>
              <p class="text-gray-400">Camiseta de celulose</p>
            </div>
          </div>

          <img
            src="https://www.jouse.com.br/static/img/common/icon/icon_chevron-gray.svg"
            alt="Seta Direita"
            class="w-2 lg:hidden"
          />
        </a>

        <!-- Suéter -->
        <a
          class="flex items-center justify-between border-b border-gray-300 p-6 transition duration-300 hover:bg-white lg:gap-4 lg:rounded-2xl lg:border-0 lg:p-4"
          href="#"
        >
          <div class="flex items-center gap-4">
            <img
              src="https://www.jouse.com.br/static/img/product/jouse-merino/icon.svg"
              alt="Sueter"
              width="24"
            />

            <div>
              <p class="font-bold">Jouse Merino</p>
              <p class="text-gray-400">Suéter de lã merino</p>
            </div>
          </div>

          <img
            src="https://www.jouse.com.br/static/img/common/icon/icon_chevron-gray.svg"
            alt="Seta Direita"
            class="w-2 lg:hidden"
          />
        </a>

        <!-- Calça -->
        <a
          class="flex items-center justify-between border-b border-gray-300 p-6 transition duration-300 hover:bg-white lg:gap-4 lg:rounded-2xl lg:border-0 lg:p-4"
          href="#"
        >
          <div class="flex items-center gap-4">
            <img
              src="https://www.jouse.com.br/static/img/product/jouse-chino/icon.svg"
              alt="Calçass"
              width="24"
            />

            <div>
              <p class="font-bold">Jouse Chino</p>
              <p class="text-gray-400">Calça Chino</p>
            </div>
          </div>

          <img
            src="https://www.jouse.com.br/static/img/common/icon/icon_chevron-gray.svg"
            alt="Seta Direita"
            class="w-2 lg:hidden"
          />
        </a>

        <!-- Carteira -->
        <a
          class="flex items-center justify-between p-6 transition duration-300 hover:bg-white lg:gap-4 lg:rounded-2xl lg:p-4"
          href="#"
        >
          <div class="flex items-center gap-4">
            <img
              src="https://www.jouse.com.br/static/img/product/jouse-serie-1/icon.svg"
              alt="Carteira"
              width="24"
            />

            <div>
              <p class="font-bold">Jouse Série 1</p>
              <p class="text-gray-400">Carteira de couro</p>
            </div>
          </div>

          <img
            src="https://www.jouse.com.br/static/img/common/icon/icon_chevron-gray.svg"
            alt="Seta Direita"
            class="w-2 lg:hidden"
          />
        </a>
      </div>
    </div>
  </transition>
</template>

<style scoped>
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.4s ease;
  max-height: 500px;
  opacity: 1;
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  max-height: 0;
  opacity: 0;
}
</style>
