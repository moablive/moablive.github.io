<script setup lang="ts">
const GITHUB_URL = "https://github.com/moablive/NaoTeEsquece";

const APP_URL = "https://naoteesquece.astralwavelabel.com";

/** Instaladores do app de computador (Tauri, release desktop-v0.1.2 do repositório). */
const RELEASE = "https://github.com/moablive/NaoTeEsquece/releases/download/desktop-v0.1.2";
const DMG_URL = `${RELEASE}/naoteesquece-0.1.2-macos-universal.dmg`;
const EXE_URL = `${RELEASE}/naoteesquece-0.1.2-windows-x64-setup.exe`;

/** Os quatro módulos do app: um único PWA, cada módulo assinado sozinho ou todos no plano completo. */
const MODULOS = [
    { icone: "fas fa-check-circle", chave: "lbsModTasks" },
    { icone: "fas fa-sticky-note", chave: "lbsModNotes" },
    { icone: "fas fa-envelope", chave: "lbsModMail" },
    { icone: "fas fa-wallet", chave: "lbsModMoney" },
] as const;
</script>

<template>
    <section id="lbs-feature" class="mx-auto max-w-[1180px] px-5 py-20">
        <div class="relative overflow-hidden rounded-[2rem] bg-linear-135 from-emerald-600 to-emerald-900 px-6 py-12 text-white sm:px-12 sm:py-16">
            <!-- Brilho decorativo, atrás do conteúdo. -->
            <div
                class="pointer-events-none absolute -bottom-24 -left-16 h-72 w-72 rounded-full bg-white/10 blur-3xl"
                aria-hidden="true"
            ></div>

            <div class="relative grid gap-8 lg:grid-cols-12 lg:items-center">
                <div class="lg:col-span-7">
                    <p class="label-mono mb-4 text-white/75">{{ $t("lbsFeatureTitle") }}</p>
                    <h2 class="flex items-center gap-4 text-[clamp(1.75rem,4.5vw,2.75rem)] leading-tight font-extrabold tracking-[-0.03em]">
                        <!-- Brasão corporativo da suíte; o título ao lado já é o texto acessível. -->
                        <img
                            src="/lbs/naoteesquece.png"
                            alt=""
                            class="h-[1.6em] w-[1.6em] shrink-0 rounded-[22%] shadow-lg ring-1 ring-white/30"
                            width="64"
                            height="64"
                        />
                        {{ $t("lbsTitle") }}
                    </h2>
                    <p class="mt-4 max-w-xl text-[15px] leading-relaxed text-white/85">{{ $t("lbsSubtitle") }}</p>

                    <p class="label-mono mt-6 inline-flex flex-wrap items-center gap-2 rounded-full bg-white/15 px-3 py-1.5">
                        <span class="h-1.5 w-1.5 animate-pulse rounded-full bg-[#68a063]" aria-hidden="true"></span>
                        {{ $t("lbsEnvLabel") }}
                    </p>
                    <p class="label-mono mt-3 ml-2 inline-flex items-center gap-2 rounded-full bg-white/15 px-3 py-1.5">
                        <i class="fas fa-mobile-alt" aria-hidden="true"></i>
                        {{ $t("lbsPwaLabel") }}
                    </p>
                    
                    <div class="mt-6 flex flex-wrap items-center gap-2">
                        <img src="https://skillicons.dev/icons?i=vue&theme=dark" alt="Vue" class="h-10" loading="lazy" title="Vue.js" />
                        <img src="https://skillicons.dev/icons?i=rust&theme=dark" alt="Rust" class="h-10" loading="lazy" title="Rust" />
                        <img src="https://skillicons.dev/icons?i=ts&theme=dark" alt="TypeScript" class="h-10" loading="lazy" title="TypeScript" />
                        <img src="https://skillicons.dev/icons?i=cloudflare&theme=dark" alt="Cloudflare" class="h-10" loading="lazy" title="Cloudflare" />
                        <img src="https://skillicons.dev/icons?i=docker&theme=dark" alt="Docker" class="h-10" loading="lazy" title="Docker" />
                    </div>
                </div>

                <div class="flex flex-col gap-5 lg:col-span-5">
                    <p class="label-mono text-white/75">{{ $t("lbsModulesLabel") }}</p>
                    <ul class="grid grid-cols-2 gap-3">
                        <li
                            v-for="m in MODULOS"
                            :key="m.chave"
                            class="flex items-center gap-3 rounded-2xl border border-white/25 bg-white/10 px-4 py-4 text-sm font-semibold"
                        >
                            <i :class="m.icone" class="w-5 text-center text-lg text-[#ffd23f]" aria-hidden="true"></i>
                            {{ $t(m.chave) }}
                        </li>
                    </ul>
                    <div class="flex flex-col gap-2">
                        <p class="label-mono text-white/75">{{ $t("lbsInstallLabel") }}</p>
                        <div class="grid grid-cols-2 gap-3">
                            <a :href="DMG_URL" download class="flex items-center gap-2 rounded-2xl border border-white/25 bg-white/10 px-4 py-3 text-sm font-semibold transition-colors hover:bg-white/20">
                                <i class="fab fa-apple w-5 text-center text-lg" aria-hidden="true"></i> {{ $t("lbsInstMac") }}
                            </a>
                            <a :href="EXE_URL" download class="flex items-center gap-2 rounded-2xl border border-white/25 bg-white/10 px-4 py-3 text-sm font-semibold transition-colors hover:bg-white/20">
                                <i class="fab fa-windows w-5 text-center text-lg" aria-hidden="true"></i> {{ $t("lbsInstWindows") }}
                            </a>
                            <a :href="APP_URL" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 rounded-2xl border border-white/25 bg-white/10 px-4 py-3 text-sm font-semibold transition-colors hover:bg-white/20">
                                <i class="fab fa-android w-5 text-center text-lg" aria-hidden="true"></i> {{ $t("lbsInstAndroid") }}
                            </a>
                            <span class="flex items-center gap-2 rounded-2xl border border-dashed border-white/25 px-4 py-3 text-sm font-semibold text-white/65" aria-disabled="true">
                                <i class="fab fa-apple w-5 text-center text-lg" aria-hidden="true"></i> {{ $t("lbsInstIos") }}
                            </span>
                        </div>
                    </div>
                    <div class="flex flex-col gap-3 sm:flex-row lg:flex-col xl:flex-row">
                        <a
                            :href="APP_URL"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="flex-1 rounded-full bg-white px-6 py-3.5 text-center text-sm font-semibold text-emerald-900 transition-transform hover:-translate-y-0.5"
                        >
                            {{ $t("lbsBtnOpen") }}
                        </a>
                        <a
                            :href="GITHUB_URL"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="flex-1 rounded-full border border-white/50 px-6 py-3.5 text-center text-sm font-semibold text-white transition-colors hover:bg-white/12"
                        >
                            <i class="fab fa-github me-1.5" aria-hidden="true"></i>{{ $t("lbsBtnGithub") }}
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>
