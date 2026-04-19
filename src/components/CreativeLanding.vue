<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

const globeImgSrc = `${import.meta.env.BASE_URL}globe.jpg`
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js'
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js'
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js'
import { OutputPass } from 'three/examples/jsm/postprocessing/OutputPass.js'

const canvasRef = ref(null)

let cleanup = () => {}

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return

  const renderer = new THREE.WebGLRenderer({
    canvas,
    antialias: true,
    alpha: false,
    powerPreference: 'high-performance',
  })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setClearColor(0x000000, 1)
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.42
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap

  const scene = new THREE.Scene()
  scene.background = new THREE.Color(0x000000)

  const camera = new THREE.PerspectiveCamera(42, 1, 0.1, 80)
  camera.position.set(0, 5.2, 9.2)
  camera.lookAt(0, 0.2, 0)

  const ambient = new THREE.AmbientLight(0xffffff, 0.24)
  scene.add(ambient)
  const key = new THREE.DirectionalLight(0xffffff, 0.78)
  key.position.set(4, 10, 6)
  key.castShadow = true
  key.shadow.mapSize.set(1024, 1024)
  key.shadow.camera.near = 0.5
  key.shadow.camera.far = 40
  key.shadow.camera.left = -12
  key.shadow.camera.right = 12
  key.shadow.camera.top = 12
  key.shadow.camera.bottom = -12
  scene.add(key)
  const rim = new THREE.DirectionalLight(0x6688ff, 0.28)
  rim.position.set(-6, 4, -4)
  scene.add(rim)

  const rgbDist = 32
  const rgbDecay = 2
  const lightR = new THREE.PointLight(0xff2244, 5.2, rgbDist, rgbDecay)
  const lightG = new THREE.PointLight(0x00ff88, 4.9, rgbDist, rgbDecay)
  const lightB = new THREE.PointLight(0x3388ff, 5.0, rgbDist, rgbDecay)
  scene.add(lightR, lightG, lightB)

  const cols = 52
  const rows = 34
  /** ระยะกลางถึงกลางช่อง — ต้อง ≥ ความกว้างบล็อกสูงสุดเพื่อไม่ให้ทับกัน */
  const spacing = 0.44
  const count = cols * rows
  const baseX = new Float32Array(count)
  const baseZ = new Float32Array(count)
  const pop = new Float32Array(count)
  const popVel = new Float32Array(count)

  const boxUnit = 0.26
  const geometry = new THREE.BoxGeometry(boxUnit, boxUnit, boxUnit)
  geometry.translate(0, boxUnit / 2, 0)
  const neonTimeUniform = { value: 0 }
  const material = new THREE.MeshStandardMaterial({
    color: 0xffffff,
    metalness: 0.52,
    roughness: 0.4,
    emissive: 0x000000,
    emissiveIntensity: 0,
    vertexColors: true,
  })
  material.onBeforeCompile = (shader) => {
    shader.uniforms.uNeonTime = neonTimeUniform
    shader.vertexShader = shader.vertexShader.replace(
      '#include <clipping_planes_pars_vertex>',
      `#include <clipping_planes_pars_vertex>
      varying vec3 vNeonWorldPos;`,
    )
    shader.vertexShader = shader.vertexShader.replace(
      '#include <worldpos_vertex>',
      `#include <worldpos_vertex>
      #if defined( USE_SHADOWMAP ) || defined( USE_ENVMAP ) || defined( USE_TRANSMISSION ) || defined( DISTANCE ) || NUM_SPOT_LIGHT_COORDS > 0
      vNeonWorldPos = worldPosition.xyz;
      #endif`,
    )
    shader.fragmentShader = shader.fragmentShader.replace(
      '#include <clipping_planes_pars_fragment>',
      `#include <clipping_planes_pars_fragment>
      uniform float uNeonTime;
      varying vec3 vNeonWorldPos;`,
    )
    shader.fragmentShader = shader.fragmentShader.replace(
      '#include <dithering_fragment>',
      `vec3 __Nn = normalize( normal );
      vec3 __Vw = normalize( cameraPosition - vNeonWorldPos );
      float __rim = pow( clamp( 1.0 - abs( dot( __Nn, __Vw ) ), 0.0, 1.0 ), 2.15 );
      float __gy = smoothstep( -0.5, 1.1, vNeonWorldPos.y + 0.12 * sin( uNeonTime * 0.95 ) );
      vec3 __neonLo = vec3( 1.55, 0.22, 1.85 );
      vec3 __neonHi = vec3( 0.08, 0.98, 1.52 );
      vec3 __rgb = 0.45 + 0.55 * cos( uNeonTime * 1.65 + vec3( 0.0, 2.1, 4.2 ) + vNeonWorldPos.x * 0.4 + vNeonWorldPos.z * 0.25 );
      vec3 __neon = mix( __neonLo, __neonHi, __gy ) * ( 0.78 + 0.22 * __rgb );
      outgoingLight += __neon * __rim * 3.45;
      #include <dithering_fragment>`,
    )
  }
  const mesh = new THREE.InstancedMesh(geometry, material, count)
  mesh.castShadow = true
  mesh.receiveShadow = true
  scene.add(mesh)

  const dummy = new THREE.Object3D()
  let idx = 0
  for (let zi = 0; zi < rows; zi++) {
    for (let xi = 0; xi < cols; xi++) {
      const x = (xi - (cols - 1) / 2) * spacing
      const z = (zi - (rows - 1) / 2) * spacing
      baseX[idx] = x
      baseZ[idx] = z
      dummy.position.set(x, 0, z)
      dummy.scale.set(1, 0.1, 1)
      dummy.updateMatrix()
      mesh.setMatrixAt(idx, dummy.matrix)
      idx++
    }
  }
  mesh.instanceMatrix.needsUpdate = true

  const instColor = new THREE.Color()
  for (let i = 0; i < count; i++) {
    instColor.setRGB(0.24, 0.24, 0.28)
    mesh.setColorAt(i, instColor)
  }
  if (mesh.instanceColor) mesh.instanceColor.needsUpdate = true

  const crossArm = spacing * 0.78
  const crossThick = 0.018
  const crossGeoH = new THREE.BoxGeometry(crossArm, crossThick, crossThick)
  const crossGeoV = new THREE.BoxGeometry(crossThick, crossThick, crossArm)
  const crossMat = new THREE.MeshStandardMaterial({
    color: 0x141418,
    metalness: 0.15,
    roughness: 0.9,
    emissive: 0x050508,
    emissiveIntensity: 0.28,
  })
  const crossMatV = crossMat.clone()
  const crossesH = new THREE.InstancedMesh(crossGeoH, crossMat, count)
  const crossesV = new THREE.InstancedMesh(crossGeoV, crossMatV, count)
  crossesH.receiveShadow = true
  crossesV.receiveShadow = true
  scene.add(crossesH, crossesV)

  for (let i = 0; i < count; i++) {
    dummy.position.set(baseX[i], 0.002, baseZ[i])
    dummy.rotation.set(0, 0, 0)
    dummy.scale.set(1, 1, 1)
    dummy.updateMatrix()
    crossesH.setMatrixAt(i, dummy.matrix)
    crossesV.setMatrixAt(i, dummy.matrix)
  }
  crossesH.instanceMatrix.needsUpdate = true
  crossesV.instanceMatrix.needsUpdate = true

  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(120, 120),
    new THREE.MeshStandardMaterial({ color: 0x0a0a0c, roughness: 1, metalness: 0 }),
  )
  ground.rotation.x = -Math.PI / 2
  ground.position.y = -0.02
  ground.receiveShadow = true
  scene.add(ground)

  const plane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0)
  const hit = new THREE.Vector3()
  const raycaster = new THREE.Raycaster()
  const pointer = new THREE.Vector2(999, 999)
  let hoverXi = -1
  let hoverZi = -1

  const setPointerFromEvent = (ev) => {
    const r = canvas.getBoundingClientRect()
    const x = ev.clientX
    const y = ev.clientY
    if (x < r.left || x > r.right || y < r.top || y > r.bottom) {
      pointer.set(999, 999)
      hoverXi = -1
      hoverZi = -1
      return
    }
    pointer.x = ((x - r.left) / r.width) * 2 - 1
    pointer.y = -((y - r.top) / r.height) * 2 + 1
  }

  const onMove = (ev) => setPointerFromEvent(ev)

  window.addEventListener('pointermove', onMove)

  let raf = 0
  let composer = null
  let bloomPass = null

  const resize = () => {
    const w = canvas.clientWidth
    const h = canvas.clientHeight
    if (w < 2 || h < 2) return
    camera.aspect = w / h
    camera.updateProjectionMatrix()
    renderer.setSize(w, h, false)
    if (!composer) {
      composer = new EffectComposer(renderer)
      composer.addPass(new RenderPass(scene, camera))
      bloomPass = new UnrealBloomPass(new THREE.Vector2(w, h), 0.62, 0.45, 0.08)
      composer.addPass(bloomPass)
      composer.addPass(new OutputPass())
    } else {
      composer.setSize(w, h)
    }
  }
  const ro = new ResizeObserver(resize)
  ro.observe(canvas.parentElement ?? canvas)
  resize()

  const updateHover = () => {
    raycaster.setFromCamera(pointer, camera)
    if (raycaster.ray.intersectPlane(plane, hit)) {
      const xi = THREE.MathUtils.clamp(
        Math.round(hit.x / spacing + (cols - 1) / 2),
        0,
        cols - 1,
      )
      const zi = THREE.MathUtils.clamp(
        Math.round(hit.z / spacing + (rows - 1) / 2),
        0,
        rows - 1,
      )
      hoverXi = xi
      hoverZi = zi
    } else {
      hoverXi = -1
    }
  }

  const tick = () => {
    raf = requestAnimationFrame(tick)
    updateHover()

    const t = performance.now() * 0.001
    neonTimeUniform.value = t
    const orbit = 6.2
    const pulse = 0.82 + 0.18 * Math.sin(t * 2.8)
    lightR.intensity = 5.0 * pulse
    lightG.intensity = 4.75 * pulse
    lightB.intensity = 4.9 * pulse
    const hueShift = t * 0.85
    lightR.color.setHSL(THREE.MathUtils.euclideanModulo(0.02 + hueShift * 0.08, 1), 1, 0.62)
    lightG.color.setHSL(THREE.MathUtils.euclideanModulo(0.33 + hueShift * 0.08, 1), 1, 0.6)
    lightB.color.setHSL(THREE.MathUtils.euclideanModulo(0.58 + hueShift * 0.08, 1), 1, 0.64)
    lightR.position.set(
      Math.cos(t * 0.62) * orbit,
      1.85 + Math.sin(t * 0.45) * 0.55,
      Math.sin(t * 0.62) * orbit * 0.68,
    )
    lightG.position.set(
      Math.cos(t * 0.62 + 2.15) * orbit * 0.88,
      2.05 + Math.sin(t * 0.38) * 0.4,
      Math.sin(t * 0.62 + 2.15) * orbit * 0.88,
    )
    lightB.position.set(
      Math.cos(t * 0.5 + 4.25) * orbit * 0.92,
      1.65 + Math.sin(t * 0.33) * 0.5,
      Math.sin(t * 0.5 + 4.25) * orbit * 0.72,
    )

    for (let i = 0; i < count; i++) {
      const xi = i % cols
      const zi = Math.floor(i / cols)
      let target = 0
      if (hoverXi >= 0) {
        const dx = Math.abs(xi - hoverXi)
        const dz = Math.abs(zi - hoverZi)
        const ring = Math.max(dx, dz)
        if (ring === 0) target = 1
        else if (ring === 1) target = 0.55
        else if (ring === 2) target = 0.22
        else if (ring === 3) target = 0.08
      }

      const k = 0.18
      const damp = 0.78
      popVel[i] += (target - pop[i]) * k
      popVel[i] *= damp
      pop[i] += popVel[i]
      pop[i] = THREE.MathUtils.clamp(pop[i], 0, 1.08)

      const lift = pop[i] * 0.72
      const maxXZ = (spacing * 0.9) / boxUnit
      const sx = THREE.MathUtils.min(1.0 + pop[i] * 0.42, maxXZ)
      const sz = sx
      const sy = 0.11 + pop[i] * 1.65

      dummy.position.set(baseX[i], lift, baseZ[i])
      dummy.scale.set(sx, sy, sz)
      dummy.rotation.set(0, 0, 0)
      dummy.updateMatrix()
      mesh.setMatrixAt(i, dummy.matrix)

      if (pop[i] < 0.04) {
        instColor.setRGB(0.22, 0.22, 0.26)
      } else {
        const hue = THREE.MathUtils.euclideanModulo(
          baseX[i] * 0.11 + baseZ[i] * 0.09 + t * 0.28,
          1,
        )
        const sat = 0.22 + pop[i] * 0.78
        const light = 0.62 + pop[i] * 0.48
        instColor.setHSL(hue, sat, light)
      }
      mesh.setColorAt(i, instColor)
    }
    mesh.instanceMatrix.needsUpdate = true
    if (mesh.instanceColor) mesh.instanceColor.needsUpdate = true

    if (composer) {
      composer.render()
    } else {
      renderer.render(scene, camera)
    }
  }
  tick()

  cleanup = () => {
    cancelAnimationFrame(raf)
    ro.disconnect()
    window.removeEventListener('pointermove', onMove)
    mesh.dispose()
    crossesH.dispose()
    crossesV.dispose()
    ground.geometry.dispose()
    ground.material.dispose()
    composer?.dispose()
    renderer.dispose()
  }
})

onUnmounted(() => {
  cleanup()
})
</script>

<template>
  <div class="page">
    <canvas ref="canvasRef" class="webgl" />

    <div class="shell">
      <header class="nav">
        <nav class="nav-links" aria-label="เมนูหลัก">
          <a href="#">หน้าแรก</a>
          <a href="#">ผลงาน</a>
          <a href="#">ไลบรารี</a>
          <a href="#">แหล่งข้อมูล</a>
        </nav>
        <div class="nav-actions">
          <a class="pill talk" href="#">คุยกัน!</a>
          <button type="button" class="icon-btn" aria-label="รีเซ็ตมุมมอง">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M3 12a9 9 0 1 0 3-7" />
              <path d="M3 3v6h6" />
            </svg>
          </button>
          <button type="button" class="icon-btn" aria-label="ขยายเต็มจอ">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7" />
            </svg>
          </button>
        </div>
      </header>

      <main class="hero">
        <div class="hero-left">
          <h1 class="headline">
            เรากำลังสร้าง<br />
            ประสบการณ์ที่เจ๋ง
          </h1>
          <p class="tags">ปัญญาประดิษฐ์ \ เว็บ3 \ UI \ 3D \ โมชัน</p>
        </div>
        <div class="hero-right">
          <figure class="globe-wrap">
            <img
              class="globe-img"
              :src="globeImgSrc"
              alt="ภาพโลก"
              width="320"
              height="320"
              loading="lazy"
              decoding="async"
            />
          </figure>
          <p class="sub">
            สร้างสรรค์เรื่องราวและดีไซน์สุดเจ๋ง ให้แบรนด์ของคุณโดดเด่นไม่ซ้ำใคร
          </p>
        </div>
      </main>

      <footer class="cta-row">
        <a class="pill outline" href="#">ติดต่อเรา</a>
        <a class="pill solid" href="#">
          เริ่มต้นใช้งาน
          <span class="plus" aria-hidden="true">+</span>
        </a>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.page {
  position: relative;
  min-height: 100svh;
  background: #000;
  color: #fafafa;
  font-family: 'DM Sans', system-ui, sans-serif;
  overflow: hidden;
}

.webgl {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}

.shell {
  position: relative;
  z-index: 1;
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  padding: 28px 40px 36px;
  box-sizing: border-box;
  pointer-events: none;
}

.shell :where(a, button) {
  pointer-events: auto;
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  gap: 28px;
  font-size: 15px;
  font-weight: 500;
  letter-spacing: 0.02em;
}

.nav-links a {
  color: rgba(255, 255, 255, 0.88);
  text-decoration: none;
}

.nav-links a:hover {
  color: #fff;
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 22px;
  border-radius: 999px;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
  border: 1px solid transparent;
}

.pill.talk {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.14);
  color: #fff;
}

.pill.talk:hover {
  background: rgba(255, 255, 255, 0.1);
}

.icon-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(255, 255, 255, 0.04);
  color: #fff;
  cursor: pointer;
  display: grid;
  place-items: center;
}

.icon-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

.hero {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.75fr);
  gap: 48px 32px;
  align-items: center;
  padding: 48px 0 32px;
}

.headline {
  margin: 0;
  font-size: clamp(2.4rem, 4.6vw, 4.1rem);
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.03em;
  color: #fff;
}

.tags {
  margin: 22px 0 0;
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.45);
}

.hero-right {
  align-self: center;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 22px;
}

.globe-wrap {
  margin: 0;
  width: min(280px, 52vw);
  aspect-ratio: 1;
  border-radius: 50%;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow:
    0 0 32px rgba(51, 255, 153, 0.2),
    0 0 64px rgba(138, 100, 255, 0.12),
    inset 0 0 40px rgba(0, 0, 0, 0.35);
  pointer-events: none;
}

.globe-img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.sub {
  margin: 0;
  font-size: clamp(1rem, 1.35vw, 1.2rem);
  line-height: 1.45;
  color: rgba(255, 255, 255, 0.72);
  max-width: 22rem;
}

.cta-row {
  display: flex;
  justify-content: flex-end;
  gap: 14px;
  flex-wrap: wrap;
  margin-top: auto;
}

.pill.outline {
  border-color: rgba(255, 255, 255, 0.35);
  color: #fff;
  background: transparent;
}

.pill.outline:hover {
  background: rgba(255, 255, 255, 0.06);
}

.pill.solid {
  background: #fff;
  color: #0a0a0a;
  gap: 10px;
}

.pill.solid:hover {
  filter: brightness(1.05);
}

.plus {
  display: inline-grid;
  place-items: center;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: #2563eb;
  color: #fff;
  font-size: 18px;
  line-height: 1;
  font-weight: 500;
}

@media (max-width: 900px) {
  .shell {
    padding: 20px 20px 28px;
  }

  .hero {
    grid-template-columns: 1fr;
    padding-top: 24px;
  }

  .hero-right {
    align-items: center;
    text-align: center;
  }

  .sub {
    max-width: 100%;
  }

  .cta-row {
    justify-content: flex-start;
  }
}
</style>
