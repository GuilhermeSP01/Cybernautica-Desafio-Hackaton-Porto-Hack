<script setup>
import { ref } from 'vue'


const activeItem = ref('armadores')
const statusOpen = ref(true)


function setActive(item) {
  activeItem.value = item
}

function toggleStatus() {
  statusOpen.value = !statusOpen.value
}

const isStatusActive = () =>
  ['terminais', 'armadores', 'rebocadores', 'praticagem', 'status'].includes(activeItem.value)
</script>

<template>
  <div class="sidebar-open">
    <div class="profile">
      <div class="content">
        <div class="overline">Desenvolvedor</div>
        <div class="title">Guilherme Silva</div>
      </div>
      <img class="union" src="/union0.svg" />
    </div>
    <div class="divider"></div>
    <div class="navigation">
      <NuxtLink
        to="/relatorios"
        class="link"
        exact
        active-class="active"
        exact-active-class="active"
      >
        <img class="icon" src="/icon-page0.svg" />
        <div class="label secondary">Relatórios</div>
      </NuxtLink>

      <NuxtLink
        to="/movimentos"
        class="link"
        active-class="active"
        exact-active-class="active"
      >
        <img class="icon" src="/icon-calendar0.svg" />
        <div class="label secondary">Movimentos</div>
      </NuxtLink>

      <div class="dropdown">
        <div
          class="link dropdown-header"
          :class="{ active: $route.name === 'status' }"
          style="cursor: pointer;"
          @click="toggleStatus"
        >
          <img class="icon" src="/icon-reports0.svg" />
          <div class="label" style="flex:1;">Status</div>
          <img
            class="icon-chevron"
            :class="{ open: statusOpen }"
            src="/icon-chevron0.svg"
            style="cursor: pointer;"
            alt="Toggle dropdown"
          />
        </div>

        <div v-if="statusOpen" class="links-container">
          <NuxtLink
            to="/status/terminais"
            class="link sub-link"
            active-class="active"
            exact
            exact-active-class="active"
          >
            <div class="label secondary">Terminais</div>
            <div class="radius"></div>
          </NuxtLink>
          <NuxtLink
            to="/status/armadores"
            class="link sub-link"
            active-class="active"
            exact
            exact-active-class="active"
          >
            <div class="label secondary">Armadores</div>
            <div class="radius"></div>
          </NuxtLink>
          <NuxtLink
            to="/status/rebocadores"
            class="link sub-link"
            active-class="active"
            exact
            exact-active-class="active"
          >
            <div class="label secondary">Rebocadores</div>
            <div class="radius"></div>
          </NuxtLink>
          <NuxtLink
            to="/status/praticagem"
            class="link sub-link"
            active-class="active"
            exact
            exact-active-class="active"
          >
            <div class="label secondary">Praticagem</div>
            <div class="radius"></div>
          </NuxtLink>
          <div class="line"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.sidebar-open {
  background: #ffffff;
  border-radius: 12px;
  border-style: solid;
  border-color: rgba(0, 0, 0, 0.1);
  border-width: 0 1px 0 0;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 24px;
  width: 256px;
  height: 720px;
  position: absolute;
  top: 0;
  left: 0;
  box-sizing: border-box;
}

.profile {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.content {
  display: flex;
  flex-direction: column;
  gap: 4px;
  flex: 1;
}

.overline {
  color: #757575;
  font-family: "Inter-Medium", sans-serif;
  font-weight: 500;
  font-size: 10px;
  line-height: 12px;
  letter-spacing: 0.4px;
  text-transform: uppercase;
}

.title {
  color: #000;
  font-family: "Inter-Medium", sans-serif;
  font-weight: 500;
  font-size: 14px;
  line-height: 20px;
}

.divider {
  background: #f6f6f6;
  border-radius: 2px;
  height: 2px;
  width: 100%;
}

.navigation {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px;
  border-radius: 8px;
  cursor: pointer;
  background: transparent;
  transition: background 0.3s;
}

.link.active {
  background: #f6f6f6;
}

.link.active .label,
.sub-link.active .label {
  color: #000;
  font-weight: 500;
}

.icon {
  width: 20px;
  height: 20px;
}

.icon-chevron {
  width: 16px;
  height: 16px;
  transition: transform 0.3s ease;
}

.icon-chevron.open {
  transform: rotate(180deg);
}

.label {
  font-family: "Inter-Medium", sans-serif;
  font-weight: 500;
  font-size: 14px;
  line-height: 20px;
  letter-spacing: -0.02em;
  color: #000;
  text-align: left;
}

.label.secondary {
  color: #757575;
}

.dropdown {
  display: flex;
  flex-direction: column;
  gap: 12px;
  align-items: flex-end;
}

.dropdown-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px;
  border-radius: 8px;
  width: 100%;
  background: transparent;
  cursor: default;
  box-sizing: border-box;
}

.dropdown-header.active {
  background: #f6f6f6;
}

.links-container {
  display: flex;
  flex-direction: column;
  gap: 4px;
  width: 172px;
  position: relative;
}

.sub-link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 12px;
  border-radius: 8px;
  position: relative;
  width: 100%;
  cursor: pointer;
  background: transparent;
  transition: background 0.3s;
}

.sub-link.active {
  background: #f6f6f6;
}

.sub-link .label {
  font-size: 12px;
  line-height: 16px;
}

.sub-link .label.secondary {
  color: #757575;
}

.radius {
  position: absolute;
  left: -13px;
  top: 50%;
  transform: translateY(-50%);
  width: 13px;
  height: 8px;
  border-radius: 0 0 0 8px;
  border-style: solid;
  border-color: #f6f6f6;
  border-width: 0 0 2px 2px;
}

.line {
  position: absolute;
  left: -13px;
  top: 0;
  bottom: 13.73%;
  width: 2px;
  background: #f6f6f6;
  height: 86.27%;
}

.union {
  width: 24px;
  height: 24px;
}

.link,
.link:visited,
.link:focus,
.link:active,
.link:hover,
.sub-link,
.sub-link:visited,
.sub-link:focus,
.sub-link:active,
.sub-link:hover {
  text-decoration: none;
  box-shadow: none;
  outline: none;
}

</style>
