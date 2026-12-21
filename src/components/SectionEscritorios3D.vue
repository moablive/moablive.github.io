<script setup lang="ts">
const APP_URL = "https://escritorios.astralwavelabel.com";

/** Destaque do Escritórios 3D (21/12/2026): a central de trabalho da empresa, uma das ferramentas mais usadas no dia a dia.
    Mesmo formato dos destaques do OmegaShell e do Não Te Esquece, em azul (a cor do app). Sem print: a tela real mostra
    dados internos, então o destaque usa só o ícone do app. Cada item da lista é uma chave de tradução. */
const RECURSOS = ["escF1", "escF2", "escF3", "escF4"] as const;
const PLATAFORMAS = [
    { icone: "fab fa-windows", chave: "escPlatWin" },
    { icone: "fab fa-apple", chave: "escPlatMac" },
    { icone: "fab fa-android", chave: "escPlatAndroid" },
    { icone: "fas fa-globe", chave: "escPlatPwa" },
] as const;
const STACK = [
    { i: "vue", t: "Vue.js" },
    { i: "ts", t: "TypeScript" },
    { i: "express", t: "Express" },
    { i: "postgres", t: "PostgreSQL" },
    { i: "rust", t: "Rust" },
    { i: "docker", t: "Docker" },
    { i: "cloudflare", t: "Cloudflare" },
];
</script>

<template>
    <section id="escritorios3d-feature" class="mx-auto max-w-[1180px] px-5 py-20">
        <div class="relative overflow-hidden rounded-[2rem] bg-linear-135 from-sky-600 to-blue-950 px-6 py-12 text-white sm:px-12 sm:py-16">
            <!-- Brilho decorativo, atrás do conteúdo. -->
            <div
                class="pointer-events-none absolute -top-24 -right-16 h-72 w-72 rounded-full bg-white/10 blur-3xl"
                aria-hidden="true"
            ></div>

            <div class="relative grid gap-10 lg:grid-cols-12 lg:items-center">
                <div class="lg:col-span-7">
                    <p class="label-mono mb-4 text-white/75">{{ $t("escFeatureTitle") }}</p>
                    <h2 class="flex items-center gap-4 text-[clamp(1.75rem,4.5vw,2.75rem)] leading-tight font-extrabold tracking-[-0.03em]">
                        <img
                            src="/escritorios3d/icone.png"
                            alt=""
                            class="h-[1.6em] w-[1.6em] shrink-0 rounded-[22%] shadow-lg ring-1 ring-white/30"
                            width="64"
                            height="64"
                        />
                        {{ $t("escTitle") }}
                    </h2>
                    <p class="mt-4 max-w-xl text-[15px] leading-relaxed text-white/85">{{ $t("escSubtitle") }}</p>

                    <ul class="mt-6 flex flex-col gap-2.5 text-[14px] leading-relaxed text-white/90">
                        <li v-for="r in RECURSOS" :key="r" class="flex gap-3">
                            <i class="fas fa-check-circle mt-1 text-sky-200" aria-hidden="true"></i>
                            <span>{{ $t(r) }}</span>
                        </li>
                    </ul>

                    <p class="label-mono mt-6 inline-flex flex-wrap items-center gap-2 rounded-full bg-white/15 px-3 py-1.5">
                        <span class="h-1.5 w-1.5 animate-pulse rounded-full bg-[#69db7c]" aria-hidden="true"></span>
                        {{ $t("escEnvLabel") }}
                    </p>

                    <div class="mt-6 flex flex-wrap items-center gap-2">
                        <img
                            v-for="s in STACK"
                            :key="s.i"
                            :src="`https://skillicons.dev/icons?i=${s.i}&theme=dark`"
                            :alt="s.t"
                            :title="s.t"
                            class="h-10"
                            loading="lazy"
                        />
                    </div>

                    <div class="mt-8 flex flex-wrap items-center gap-3">
                        <a
                            :href="APP_URL"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="inline-flex items-center gap-2 rounded-full bg-white px-6 py-3.5 text-sm font-semibold text-blue-950 transition-transform hover:-translate-y-0.5"
                        >
                            <i class="fas fa-arrow-up-right-from-square" aria-hidden="true"></i> {{ $t("escBtnOpen") }}
                        </a>
                    </div>
                    <p class="mt-3 text-[12px] text-white/70">{{ $t("escAccessNote") }}</p>
                </div>

                <!-- Onde instala: o que o app oferece na tela de entrada. -->
                <div class="lg:col-span-5">
                    <p class="label-mono mb-3 text-white/75">{{ $t("escInstallTitle") }}</p>
                    <ul class="grid grid-cols-2 gap-3">
                        <li
                            v-for="p in PLATAFORMAS"
                            :key="p.chave"
                            class="flex flex-col items-start gap-2 rounded-2xl bg-white/10 p-4 ring-1 ring-white/20"
                        >
                            <i :class="[p.icone, 'text-2xl']" aria-hidden="true"></i>
                            <span class="text-sm font-semibold">{{ $t(p.chave) }}</span>
                        </li>
                        <li class="col-span-2 flex items-center gap-3 rounded-2xl bg-white/5 p-4 ring-1 ring-white/15">
                            <i class="fab fa-apple text-2xl opacity-60" aria-hidden="true"></i>
                            <span class="flex-1 text-sm font-semibold opacity-80">{{ $t("escPlatIos") }}</span>
                            <span class="label-mono rounded-full bg-white/15 px-2.5 py-1">{{ $t("escSoon") }}</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>
</template>
