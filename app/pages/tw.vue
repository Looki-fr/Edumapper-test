<template>
    <main class="min-h-dvh overflow-y-auto p-6 md:p-10 bg-gray-50">
      <!-- En-tête -->
      <section class="max-w-4xl mx-auto">
        <h1 class="text-3xl md:text-4xl font-bold">Tailwind v4 — Page de test</h1>
        <p class="mt-2 opacity-70">Vérification rapide : typo, couleurs, spacing, responsive, focus/hover.</p>
      </section>
  
      <!-- Couleurs & typo -->
      <section class="max-w-4xl mx-auto mt-8 grid gap-4 md:grid-cols-3">
        <div class="rounded-2xl border p-4 shadow bg-white">
          <h2 class="text-xl font-semibold">Typo</h2>
          <p class="mt-2 text-sm">Texte normal</p>
          <p class="mt-1 text-sm font-semibold">Texte semi-bold</p>
          <p class="mt-1 text-sm italic">Texte italic</p>
          <p class="mt-1 text-[13px] opacity-60">Taille arbitraire (13px)</p>
        </div>
  
        <div class="rounded-2xl border p-4 shadow bg-white">
          <h2 class="text-xl font-semibold">Couleurs</h2>
          <div class="mt-3 flex items-center gap-3">
            <span class="inline-block h-6 w-6 rounded bg-black/80"></span>
            <span class="inline-block h-6 w-6 rounded bg-gray-300"></span>
            <span class="inline-block h-6 w-6 rounded bg-blue-500"></span>
            <span class="inline-block h-6 w-6 rounded bg-emerald-500"></span>
            <span class="inline-block h-6 w-6 rounded bg-red-500"></span>
          </div>
          <p class="mt-2 text-sm opacity-70">Vérifie les swatches ci-dessus.</p>
        </div>
  
        <div class="rounded-2xl border p-4 shadow bg-white">
          <h2 class="text-xl font-semibold">Spacing</h2>
          <div class="mt-3 flex gap-2">
            <div class="h-6 w-6 rounded bg-gray-200"></div>
            <div class="h-6 w-6 rounded bg-gray-200"></div>
            <div class="h-6 w-6 rounded bg-gray-200"></div>
          </div>
          <p class="mt-2 text-sm opacity-70">Gap-2 entre éléments.</p>
        </div>
      </section>
  
      <!-- Boutons & états -->
      <section class="max-w-4xl mx-auto mt-8 grid gap-4 md:grid-cols-2">
        <div class="rounded-2xl border p-4 shadow bg-white">
          <h2 class="text-xl font-semibold">Boutons</h2>
          <div class="mt-3 flex flex-wrap items-center gap-3">
            <button type="button" class="px-4 py-2 rounded-xl border hover:shadow-md active:scale-[0.98] transition">
              Neutre
            </button>
            <button type="button" class="px-4 py-2 rounded-xl bg-blue-600 text-white hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-400/60">
              Primaire
            </button>
            <button type="button" class="px-4 py-2 rounded-xl bg-emerald-600 text-white hover:bg-emerald-700 disabled:opacity-50" disabled>
              Désactivé
            </button>
          </div>
        </div>
  
        <div class="rounded-2xl border p-4 shadow bg-white">
          <h2 class="text-xl font-semibold">Formulaires</h2>
          <form class="mt-3 grid gap-3">
            <input type="text" placeholder="Texte…" class="w-full rounded-lg border px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-400/60" />
            <select class="w-full rounded-lg border px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-400/60">
              <option>Option A</option>
              <option>Option B</option>
            </select>
            <label class="inline-flex items-center gap-2">
              <input type="checkbox" class="h-4 w-4 rounded border focus:ring-2 focus:ring-blue-400/60" />
              <span class="text-sm">Checkbox</span>
            </label>
          </form>
        </div>
      </section>
  
      <!-- Responsive -->
      <section class="max-w-4xl mx-auto mt-8 rounded-2xl border p-4 shadow bg-white">
        <h2 class="text-xl font-semibold">Responsive</h2>
        <p class="mt-2 text-sm opacity-70">Redimensionne la fenêtre : la grille passe de 1 → 3 → 6 colonnes.</p>
        <div class="mt-3 grid grid-cols-2 gap-2 sm:grid-cols-3 md:grid-cols-6">
          <div class="h-10 rounded bg-gray-200"></div><div class="h-10 rounded bg-gray-200"></div><div class="h-10 rounded bg-gray-200"></div>
          <div class="h-10 rounded bg-gray-200"></div><div class="h-10 rounded bg-gray-200"></div><div class="h-10 rounded bg-gray-200"></div>
        </div>
      </section>
  
      <!-- Ombres / radius -->
      <section class="max-w-4xl mx-auto mt-8 grid gap-4 md:grid-cols-3">
        <div class="rounded-lg border p-4 shadow-sm bg-white">shadow-sm</div>
        <div class="rounded-xl border p-4 shadow bg-white ring-1 ring-black/5">shadow + ring</div>
        <div class="rounded-2xl border p-4 shadow-lg bg-white">shadow-lg</div>
        <div class="rounded-2xl border p-4 shadow-xl bg-white">shadow-xl</div>
        <div class="rounded-2xl border p-4 shadow-2xl bg-white">shadow-2xl</div>
        <div class="rounded-2xl border p-4 drop-shadow-lg bg-white">drop-shadow-lg (sur contenu)</div>
      </section>
  
      <!-- Espace bas pour éviter le blocage par la barre du navigateur mobile -->
      <div class="h-24"></div>
    </main>
  </template>
  
  <script setup lang="ts">
  // rien de spécial — on teste les classes Tailwind
  </script>
  