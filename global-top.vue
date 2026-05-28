<template>
  <div
    v-if="$slidev.nav.currentLayout !== 'cover' && $slidev.nav.currentLayout !== 'intro' && $slidev.nav.currentLayout !== 'end'"
    class="pm-logo-global"
  >
    <a href="https://www.youtube.com/c/programmingmentorua">
      <img src="/pm-logo.jpg" alt="Programming Mentor" />
    </a>
  </div>

  <div
    v-if="$slidev.nav.currentLayout !== 'cover' && $slidev.nav.currentLayout !== 'intro' && $slidev.nav.currentLayout !== 'end'"
    class="page-counter-global"
  >
    {{ $slidev.nav.currentSlideNo }} / {{ $slidev.nav.total }}
  </div>
</template>

<style>
.pm-logo-global {
  position: fixed;
  bottom: 10px;
  left: 20px;
  z-index: 100;
  pointer-events: auto;
}

.pm-logo-global img {
  height: 24px;
  width: 24px;
  border-radius: 9999px;
}

.pm-logo-global a {
  text-decoration: none;
  border: 2.4px solid transparent;
  display: block;
}

.pm-logo-global a:hover {
  border-color: var(--slidev-theme-primary);
}

.page-counter-global {
  position: fixed;
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  pointer-events: none;
  font-family: var(--slidev-code-font-family, monospace);
  font-size: 11px;
  line-height: 1;
  padding: 4px 10px;
  border-radius: 9999px;
  background: rgba(0, 0, 0, 0.35);
  color: rgba(255, 255, 255, 0.85);
  letter-spacing: 0.04em;
}
</style>
