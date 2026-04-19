<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js'
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js'
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js'

const root = ref(null)
const activeTab = ref('MAP')
const feedKey = ref(0)
let dispose = () => {}

// Convert lat/lon to 3D position on sphere
function latLonToVec3(lat, lon, radius) {
  const phi = (90 - lat) * (Math.PI / 180)
  const theta = (lon + 180) * (Math.PI / 180)
  return new THREE.Vector3(
    -radius * Math.sin(phi) * Math.cos(theta),
    radius * Math.cos(phi),
    radius * Math.sin(phi) * Math.sin(theta)
  )
}

// Marker locations (lat, lon)
const MARKERS = [
  { lat: 28.6, lon: 77.2, label: 'New Delhi' },
  { lat: 19.0, lon: 72.8, label: 'Mumbai' },
  { lat: 1.3, lon: 103.8, label: 'Singapore' },
  { lat: 35.6, lon: 139.7, label: 'Tokyo' },
  { lat: 31.2, lon: 121.5, label: 'Shanghai' },
  { lat: 25.2, lon: 55.3, label: 'Dubai' },
  { lat: 51.5, lon: -0.1, label: 'London' },
  { lat: -33.9, lon: 18.4, label: 'Cape Town' },
  { lat: 55.7, lon: 37.6, label: 'Moscow' },
  { lat: 13.7, lon: 100.5, label: 'Bangkok' },
]

onMounted(() => {
  const el = root.value
  if (!el) return

  // ─── Scene ───────────────────────────────────────────────
  const scene = new THREE.Scene()
  scene.background = new THREE.Color(0x000000)

  // Stars
  const starGeo = new THREE.BufferGeometry()
  const starCount = 2000
  const starPositions = new Float32Array(starCount * 3)
  for (let i = 0; i < starCount * 3; i++) {
    starPositions[i] = (Math.random() - 0.5) * 200
  }
  starGeo.setAttribute('position', new THREE.BufferAttribute(starPositions, 3))
  const starMat = new THREE.PointsMaterial({ color: 0xffffff, size: 0.15, transparent: true, opacity: 0.6 })
  scene.add(new THREE.Points(starGeo, starMat))

  // ─── Camera ──────────────────────────────────────────────
  const camera = new THREE.PerspectiveCamera(45, 1, 0.1, 1000)
  camera.position.set(0, 0, 3.2)

  // ─── Renderer ────────────────────────────────────────────
  const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 0.3
  el.appendChild(renderer.domElement)

  // ─── Bloom post-processing ───────────────────────────────
  const composer = new EffectComposer(renderer)
  composer.addPass(new RenderPass(scene, camera))
  const bloom = new UnrealBloomPass(
    new THREE.Vector2(el.clientWidth, el.clientHeight),
    0.8,   // strength
    0.6,   // radius
    0.05   // threshold ต่ำ = dot เรืองแสงง่าย
  )
  composer.addPass(bloom)

  // ─── Globe ───────────────────────────────────────────────
  const RADIUS = 1.3
  const globeGroup = new THREE.Group()
  scene.add(globeGroup)

  // ─── Earth texture → green digital shader ────────────────
  // Load earth texture from CDN, convert to green via shader
  const textureLoader = new THREE.TextureLoader()
  textureLoader.crossOrigin = 'anonymous'

  // Earth day map (NASA Blue Marble via unpkg/cdn)
  const earthTex = textureLoader.load(
    'https://unpkg.com/three@0.175.0/examples/textures/planets/earth_atmos_2048.jpg'
  )

  // Green digital earth shader
  const earthMat = new THREE.ShaderMaterial({
    uniforms: {
      earthMap: { value: earthTex },
      time: { value: 0 },
    },
    vertexShader: `
      varying vec2 vUv;
      varying vec3 vNormal;
      void main() {
        vUv = uv;
        vNormal = normalize(normalMatrix * normal);
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: `
      uniform sampler2D earthMap;
      uniform float time;
      varying vec2 vUv;
      varying vec3 vNormal;

      void main() {
        vec4 tex = texture2D(earthMap, vUv);

        // Convert to luminance
        float lum = dot(tex.rgb, vec3(0.299, 0.587, 0.114));

        // Land = bright, ocean = dark — boost contrast
        float land = smoothstep(0.08, 0.55, lum);

        // Dot matrix grid
        vec2 grid = fract(vUv * vec2(320.0, 160.0));
        float dot = smoothstep(0.45, 0.35, length(grid - 0.5));

        // Land bright green dots, ocean very dim
        float oceanDim = 0.0003;
        float landBright = 0.0 + 0.003 * sin(time * 0.5 + vUv.x * 5.0);
        float brightness = mix(oceanDim, landBright, land) * dot;

        // Rim darkening (edge looks more 3D)
        float facing = max(dot(vNormal, vec3(0.0, 0.0, 1.0)), 0.0);
        brightness *= (0.3 + 0.7 * facing);

        vec3 greenColor = vec3(0.0, brightness, brightness * 0.3);

        gl_FragColor = vec4(greenColor, 0.1);
      }
    `,
  })

  const earthSphere = new THREE.Mesh(
    new THREE.SphereGeometry(RADIUS, 128, 128),
    earthMat
  )
  globeGroup.add(earthSphere)

  // Subtle dot overlay on top for extra digital feel
  const dotCount = 8000
  const dotGeo = new THREE.BufferGeometry()
  const dotPositions = []
  for (let i = 0; i < dotCount; i++) {
    const phi = Math.acos(-1 + (2 * i) / dotCount)
    const theta = Math.sqrt(dotCount * Math.PI) * phi
    dotPositions.push(
      RADIUS * 1.002 * Math.sin(phi) * Math.cos(theta),
      RADIUS * 1.002 * Math.cos(phi),
      RADIUS * 1.002 * Math.sin(phi) * Math.sin(theta)
    )
  }
  dotGeo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(dotPositions), 3))
  const dotMat = new THREE.PointsMaterial({
    color: 0x00ff55,
    size: 0.006,
    transparent: true,
    opacity: 0.12,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
  })
  globeGroup.add(new THREE.Points(dotGeo, dotMat))



  // Atmosphere glow
  const atmGeo = new THREE.SphereGeometry(RADIUS * 1.15, 64, 64)
  const atmMat = new THREE.ShaderMaterial({
    uniforms: {
      glowColor: { value: new THREE.Color(0x00ff44) },
    },
    vertexShader: `
      varying vec3 vNormal;
      void main() {
        vNormal = normalize(normalMatrix * normal);
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: `
      uniform vec3 glowColor;
      varying vec3 vNormal;
      void main() {
        float intensity = pow(0.65 - dot(vNormal, vec3(0,0,1.0)), 3.0);
        gl_FragColor = vec4(glowColor, intensity * 0.06);
      }
    `,
    side: THREE.BackSide,
    blending: THREE.AdditiveBlending,
    transparent: true,
    depthWrite: false,
  })
  globeGroup.add(new THREE.Mesh(atmGeo, atmMat))

  // Inner glow
  const innerGlowMat = new THREE.ShaderMaterial({
    uniforms: {
      glowColor: { value: new THREE.Color(0x00cc33) },
    },
    vertexShader: `
      varying vec3 vNormal;
      void main() {
        vNormal = normalize(normalMatrix * normal);
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: `
      uniform vec3 glowColor;
      varying vec3 vNormal;
      void main() {
        float intensity = pow(0.5 - dot(vNormal, vec3(0,0,1.0)), 4.0);
        gl_FragColor = vec4(glowColor, intensity * 0.03);
      }
    `,
    side: THREE.FrontSide,
    blending: THREE.AdditiveBlending,
    transparent: true,
    depthWrite: false,
  })
  globeGroup.add(new THREE.Mesh(new THREE.SphereGeometry(RADIUS, 64, 64), innerGlowMat))

  // ─── Rings ───────────────────────────────────────────────
  function createRing(innerR, outerR, tilt, color, opacity) {
    const ring = new THREE.Mesh(
      new THREE.RingGeometry(innerR, outerR, 128),
      new THREE.MeshBasicMaterial({
        color,
        side: THREE.DoubleSide,
        transparent: true,
        opacity,
        blending: THREE.AdditiveBlending,
        depthWrite: false,
      })
    )
    ring.rotation.x = tilt
    return ring
  }
  globeGroup.add(createRing(1.5, 1.55, Math.PI / 2.2, 0x00ff66, 0.25))
  globeGroup.add(createRing(1.65, 1.68, Math.PI / 2.5, 0x00cc44, 0.15))
  globeGroup.add(createRing(1.8, 1.805, Math.PI / 2.8, 0x00aa33, 0.1))



  // ─── Lighting ────────────────────────────────────────────
  scene.add(new THREE.AmbientLight(0x003311, 0.3))
  const dirLight = new THREE.DirectionalLight(0x00ff66, 0.1)
  dirLight.position.set(5, 3, 5)
  scene.add(dirLight)

  // ─── Mouse drag rotation ──────────────────────────────────
  let isDragging = false
  let prevMouse = { x: 0, y: 0 }
  let rotVelocity = { x: 0, y: 0 }
  let autoRotate = true

  const onMouseDown = (e) => {
    isDragging = true
    autoRotate = false
    prevMouse = { x: e.clientX, y: e.clientY }
    rotVelocity = { x: 0, y: 0 }
  }
  const onMouseMove = (e) => {
    if (!isDragging) return
    const dx = e.clientX - prevMouse.x
    const dy = e.clientY - prevMouse.y
    rotVelocity.x = dy * 0.005
    rotVelocity.y = dx * 0.005
    globeGroup.rotation.x += rotVelocity.x
    globeGroup.rotation.y += rotVelocity.y
    prevMouse = { x: e.clientX, y: e.clientY }
  }
  const onMouseUp = () => {
    isDragging = false
  }

  // Touch support
  const onTouchStart = (e) => {
    isDragging = true
    autoRotate = false
    prevMouse = { x: e.touches[0].clientX, y: e.touches[0].clientY }
    rotVelocity = { x: 0, y: 0 }
  }
  const onTouchMove = (e) => {
    if (!isDragging) return
    const dx = e.touches[0].clientX - prevMouse.x
    const dy = e.touches[0].clientY - prevMouse.y
    rotVelocity.x = dy * 0.005
    rotVelocity.y = dx * 0.005
    globeGroup.rotation.x += rotVelocity.x
    globeGroup.rotation.y += rotVelocity.y
    prevMouse = { x: e.touches[0].clientX, y: e.touches[0].clientY }
  }
  const onTouchEnd = () => { isDragging = false }

  el.addEventListener('mousedown', onMouseDown)
  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('mouseup', onMouseUp)
  el.addEventListener('touchstart', onTouchStart, { passive: true })
  window.addEventListener('touchmove', onTouchMove, { passive: true })
  window.addEventListener('touchend', onTouchEnd)

  // ─── Resize ──────────────────────────────────────────────
  const resize = () => {
    const w = el.clientWidth
    const h = el.clientHeight
    if (w < 1 || h < 1) return
    camera.aspect = w / h
    camera.updateProjectionMatrix()
    renderer.setSize(w, h)
    composer.setSize(w, h)
  }
  const ro = new ResizeObserver(resize)
  ro.observe(el)
  resize()

  // ─── Animation loop ──────────────────────────────────────
  let raf = 0
  const AUTO_SPEED = 0.0015
  let elapsed = 0

  // Intro animation: camera zooms out, globe stays fixed
  const INTRO_DURATION = 2.2
  const CAM_START_Z = 1.0     // เริ่มใกล้มาก (เหมือนอยู่บนดาว)
  const CAM_END_Z = 3.2       // ตำแหน่งปกติ
  camera.position.z = CAM_START_Z

  function easeOutCubic(t) {
    return 1 - Math.pow(1 - t, 3)
  }

  const tick = () => {
    raf = requestAnimationFrame(tick)
    elapsed += 0.016

    // Update shader time
    earthMat.uniforms.time.value = elapsed
    if (atmMat.uniforms?.time) atmMat.uniforms.time.value = elapsed

    // Intro zoom out (camera pulls back, globe stays)
    const introT = Math.min(elapsed / INTRO_DURATION, 1.0)
    const eased = easeOutCubic(introT)
    camera.position.z = CAM_START_Z + (CAM_END_Z - CAM_START_Z) * eased

    if (!isDragging) {
      // Inertia
      rotVelocity.x *= 0.95
      rotVelocity.y *= 0.95
      globeGroup.rotation.x += rotVelocity.x
      globeGroup.rotation.y += rotVelocity.y

      // Auto rotate when velocity is small
      if (Math.abs(rotVelocity.y) < 0.0001) {
        globeGroup.rotation.y += AUTO_SPEED
      }
    }

    // Clamp vertical rotation
    globeGroup.rotation.x = Math.max(-Math.PI / 3, Math.min(Math.PI / 3, globeGroup.rotation.x))

    composer.render()
  }
  tick()

  // ─── Cleanup ─────────────────────────────────────────────
  dispose = () => {
    cancelAnimationFrame(raf)
    ro.disconnect()
    el.removeEventListener('mousedown', onMouseDown)
    window.removeEventListener('mousemove', onMouseMove)
    window.removeEventListener('mouseup', onMouseUp)
    el.removeEventListener('touchstart', onTouchStart)
    window.removeEventListener('touchmove', onTouchMove)
    window.removeEventListener('touchend', onTouchEnd)
    composer.dispose()
    renderer.dispose()
    if (renderer.domElement.parentNode === el) {
      el.removeChild(renderer.domElement)
    }
  }
})

onUnmounted(() => dispose())
</script>

<template>
  <div class="globe-wrap">
    <div class="nav-tabs">
      <button class="tab" :class="{ active: activeTab === 'MAP' }" @click="activeTab = 'MAP'">MAP</button>
      <button class="tab" :class="{ active: activeTab === 'FEED' }" @click="activeTab = 'FEED'; feedKey++">FEED</button>
    </div>

    <!-- Feed panel -->
    <transition name="feed">
      <div v-if="activeTab === 'FEED'" class="feed-panel">
        <p class="feed-text" :key="feedKey">ยินดีต้อนรับสู่โลกของเรา</p>
      </div>
    </transition>

    <div class="intro-overlay" />
    <div ref="root" class="stage" />
  </div>
</template>

<style scoped>
.globe-wrap {
  position: relative;
  width: 100%;
  height: 100svh;
  background: #000;
  overflow: hidden;
  cursor: grab;
}
.globe-wrap:active {
  cursor: grabbing;
}

.intro-overlay {
  position: absolute;
  inset: 0;
  background: #000;
  z-index: 5;
  pointer-events: none;
  animation: fadeOut 2.2s ease-out forwards;
}

@keyframes fadeOut {
  0% { opacity: 1; }
  100% { opacity: 0; }
}

.nav-tabs {
  position: absolute;
  top: 20px;
  right: 24px;
  z-index: 10;
  display: flex;
  gap: 0;
  border: 1.5px solid #00ff66;
  border-radius: 999px;
  overflow: hidden;
  opacity: 0;
  animation: fadeIn 0.8s ease-out 1.8s forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}

@keyframes zoomInText {
  0% {
    opacity: 0;
    transform: scale(0.1);
    filter: blur(20px);
  }
  70% {
    opacity: 1;
    filter: blur(0px);
  }
  100% {
    opacity: 1;
    transform: scale(1);
    filter: blur(0px);
  }
}

.tab {
  background: transparent;
  border: none;
  color: #00ff66;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  padding: 6px 18px;
  cursor: pointer;
  transition: background 0.2s;
}

.tab.active {
  background: #00ff6622;
}

.tab:hover {
  background: #00ff6633;
}

.feed-panel {
  position: absolute;
  inset: 0;
  z-index: 6;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(6px);
}

.feed-text {
  color: #ffffffff;
  font-size: 3.5rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-shadow: 0 0 20px #ffffff88, 0 0 40px #ffffff44;
  margin: 0;
  animation: zoomInText 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.feed-enter-active,
.feed-leave-active {
  transition: opacity 0.4s ease;
}
.feed-enter-from,
.feed-leave-to {
  opacity: 0;
}

.stage {
  width: 100%;
  height: 100%;
}

.stage :deep(canvas) {
  display: block;
  width: 100% !important;
  height: 100% !important;
}
</style>
