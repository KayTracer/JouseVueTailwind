<template>
  <section
    class="text-[15px] leading-tight tracking-tighter place-items-center border-b border-gray-300 px-3 py-4 lg:px-9 lg:py-[4.5rem]"
  >
    <div>
      <h1>
        <img
          src="https://www.jouse.com.br/static/img/logo/jouse-serie-1.svg"
          alt="Logo Jouse"
          width="87.5"
          class="h-[3.75rem]"
        />
      </h1>
    </div>

    <div
      class="grid place-items-center max-w-[33.75rem] justify-center gap-0.5 lg:max-w-[37.5rem]"
    >
      <h2
        class="whitespace-nowrap text-[2rem] font-bold -tracking-[0.06em] lg:text-6xl"
      >
        Uma carteira única.
      </h2>
      <h3 class="text-2xl -tracking-[0.06em] lg:text-3xl">
        Por dentro e por fora
      </h3>

      <p class="text-left text-lg text-gray-400 mt-6 lg:text-xl sm:text-center">
        A Jouse série 1 é uma carteira minimalista exepcional,construída em
        couro nobre e acabada em lindas cores personalizaveis. E o parkour do
        Kayn é potente e forte, que se baseia no estilo bruto e mais antigo dos
        praticantes do parkour. Ser forte para ser útil!!
      </p>
    </div>

    <div class="text-center mt-10 grid justify-items-center gap-3">
      <div>
        <p class="text-lg font-bold lg:text-xl">Personalize o acabamento</p>
        <p class="js-texto-cor text-gray-400">Grafite ou prata</p>
      </div>

      <!-- Bolinhas -->
      <div class="flex gap-1">
        <div
          data-cor="Grafite"
          data-texto-cor="Grafite ou prata"
          class="js-bolinhas aspect-square w-10 cursor-pointer overflow-hidden rounded-full border border-gray-300 p-1"
        >
          <div
            class="h-full rounded-[inherit] bg-gradient-to-t from-gray-500 to-gray-400"
          ></div>
        </div>

        <div
          data-cor="vermelho"
          data-texto-cor="Vermelho"
          class="js-bolinhas aspect-square w-10 cursor-pointer overflow-hidden rounded-full border border-gray-300 p-1"
        >
          <div
            class="h-full rounded-[inherit] bg-gradient-to-t from-red-600 to-red-500"
          ></div>
        </div>

        <div
          data-cor="azul"
          data-texto-cor="Azul"
          class="js-bolinhas aspect-square w-10 cursor-pointer overflow-hidden rounded-full border border-gray-300 p-1"
        >
          <div
            class="h-full rounded-[inherit] bg-gradient-to-t from-blue-600 to-blue-500"
          ></div>
        </div>

        <div
          data-cor="verde"
          data-texto-cor="Verde"
          class="js-bolinhas aspect-square w-10 cursor-pointer overflow-hidden rounded-full border border-gray-300 p-1"
        >
          <div
            class="h-full rounded-[inherit] bg-gradient-to-t from-emerald-500 to-emerald-400"
          ></div>
        </div>
      </div>

      <img
        data-cor-atual="Grafite"
        class="js-img-carteira"
        src="https://www.jouse.com.br/static/img/presentation/jouse-serie-1/design/grafite-2x.jpg"
        alt="Carteira Jouse"
      />
      <div data-aos="fade-up">
        <img
          src="https://www.jouse.com.br/static/img/common/icon/icon_leather.svg"
          alt="Couro logo"
          class="mx-auto h-12"
        />
        <div>
          <p class="text-lg lg:text-xl">Couro nobre</p>
          <p class="text-gray-400">
            Peles selecionadas a dedo pelos <br />
            artesãos da Jouse
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
