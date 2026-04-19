<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

const root = ref(null)

/** เอ็กซ์พอร์ตจาก Blender เป็น glTF Binary แล้ววางที่ `public/models/model.glb` */
const MODEL_URL = `${import.meta.env.BASE_URL}models/model.glb`

let dispose = () => {}

function disposeObject3D(object) {
  object.traverse((child) => {
    if (child.geometry) child.geometry.dispose()
    const mats = child.material
    if (!mats) return
    const list = Array.isArray(mats) ? mats : [mats]
    for (const m of list) {
      m.dispose?.()
    }
  })
}

function normalizeModel(object, targetSize = 2) {
  const box = new THREE.Box3().setFromObject(object)
  const size = new THREE.Vector3()
  box.getSize(size)
  const max = Math.max(size.x, size.y, size.z, 1e-6)
  object.scale.multiplyScalar(targetSize / max)
  box.setFromObject(object)
  const center = new THREE.Vector3()
  box.getCenter(center)
  object.position.sub(center)
}

onMounted(() => {
  const el = root.value
  if (!el) return

  const scene = new THREE.Scene()
  scene.background = new THREE.Color(0x16171d)

  const camera = new THREE.PerspectiveCamera(50, 1, 0.1, 100)
  camera.position.set(0.8, 0.6, 2.4)

  const renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  el.appendChild(renderer.domElement)

  scene.add(new THREE.AmbientLight(0xffffff, 0.55))
  const key = new THREE.DirectionalLight(0xffffff, 1.05)
  key.position.set(2, 3, 4)
  scene.add(key)

  let spin = null

  const setFallbackBox = () => {
    const geometry = new THREE.BoxGeometry(1, 1, 1)
    const material = new THREE.MeshStandardMaterial({
      color: 0xc084fc,
      metalness: 0.25,
      roughness: 0.45,
    })
    const mesh = new THREE.Mesh(geometry, material)
    scene.add(mesh)
    spin = mesh
  }

  const loader = new GLTFLoader()
  loader.load(
    MODEL_URL,
    (gltf) => {
      const model = gltf.scene
      normalizeModel(model, 2)
      scene.add(model)
      spin = model
    },
    undefined,
    () => {
      if (!spin) setFallbackBox()
    },
  )

  let raf = 0

  const resize = () => {
    const w = el.clientWidth
    const h = el.clientHeight
    if (w < 1 || h < 1) return
    camera.aspect = w / h
    camera.updateProjectionMatrix()
    renderer.setSize(w, h)
  }

  const ro = new ResizeObserver(resize)
  ro.observe(el)
  resize()

  const tick = () => {
    raf = requestAnimationFrame(tick)
    if (spin) {
      spin.rotation.y += 0.01
    }
    renderer.render(scene, camera)
  }
  tick()

  dispose = () => {
    cancelAnimationFrame(raf)
    ro.disconnect()
    if (spin) {
      scene.remove(spin)
      disposeObject3D(spin)
      spin = null
    }
    renderer.dispose()
    if (renderer.domElement.parentNode === el) {
      el.removeChild(renderer.domElement)
    }
  }
})

onUnmounted(() => {
  dispose()
})
</script>

<template>
  <div class="wrap">
    <header class="bar">
      <h1 class="title">Three.js กับ Vue</h1>
      <p class="hint">
        เอ็กซ์พอร์ตจาก Blender เป็น <strong>glTF 2.0 (.glb)</strong> แล้ววางที่
        <code>public/models/model.glb</code> — ถ้ายังไม่มีไฟล์จะแสดงลูกบ้านชั่วคราว
      </p>
    </header>
    <div ref="root" class="stage" />
  </div>
</template>

<style scoped>
.wrap {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  width: 100%;
  min-height: 100svh;
  box-sizing: border-box;
}

.bar {
  padding: 20px 24px;
  text-align: left;
  border-bottom: 1px solid var(--border, #2e303a);
}

.title {
  margin: 0 0 6px;
  font-size: 1.35rem;
}

.hint {
  margin: 0;
  font-size: 0.95rem;
  opacity: 0.85;
}

.hint code {
  font-size: 0.88em;
}

.stage {
  flex: 1;
  min-height: 360px;
  width: 100%;
}

.stage :deep(canvas) {
  display: block;
  width: 100%;
  height: 100%;
}
</style>
