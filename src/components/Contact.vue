<script setup>
import { onMounted, onUnmounted, ref, nextTick } from 'vue'
import MagneticButton from './MagneticButton.vue'

const sectionRef = ref(null)
const canvasRef = ref(null)
const contentRef = ref(null)

// Konstanta animasi & rendering (didefinisikan sekali, bebas alokasi per frame)
const TWO_PI = Math.PI * 2
const PARTICLE_COLOR = 'rgba(136, 208, 209, 0.8)'
const FRICTION = 0.92
const SPRING = 0.006
const HOVER_REPULSE_RADIUS = 120
const HOVER_REPULSE_RADIUS_SQ = HOVER_REPULSE_RADIUS * HOVER_REPULSE_RADIUS
const WANDER_REPULSE_RADIUS = 100
const WANDER_REPULSE_RADIUS_SQ = WANDER_REPULSE_RADIUS * WANDER_REPULSE_RADIUS
const LINE_MAX_DIST = 150
const LINE_MAX_DIST_SQ = LINE_MAX_DIST * LINE_MAX_DIST
const LINE_BUCKET_COUNT = 8
const INV_BUCKET_WIDTH = LINE_BUCKET_COUNT / LINE_MAX_DIST
const LINE_STYLES = Array.from({ length: LINE_BUCKET_COUNT }, (_, i) => {
  const alpha = (0.4 - ((i + 0.5) / LINE_BUCKET_COUNT) * 0.4).toFixed(3)
  return `rgba(136, 208, 209, ${alpha})`
})

// TypedArray (Structure of Arrays) agar cache-friendly & minim GC pressure
let particleCount = 0
let destXArr = new Float32Array(0)
let destYArr = new Float32Array(0)
let xArr = new Float32Array(0)
let yArr = new Float32Array(0)
let vxArr = new Float32Array(0)
let vyArr = new Float32Array(0)
let wanderVxArr = new Float32Array(0)
let wanderVyArr = new Float32Array(0)
let sizeArr = new Float32Array(0)

let bucketIndices = Array.from({ length: LINE_BUCKET_COUNT }, () => new Uint16Array(0))
const bucketCounts = new Uint16Array(LINE_BUCKET_COUNT)

let ctx = null
let canvasWidth = 0
let canvasHeight = 0
let animationFrameId = null
let resizeTimerId = null
let lastTimestamp = 0

let mouseX = -1000
let mouseY = -1000
let isMouseActive = false
let isHoveringContent = false
let isInViewport = false
let isPageVisible = true
let prefersReducedMotion = false

let cachedRect = null
let rectDirty = true
let sectionEl = null
let contentEl = null
let resizeObserver = null
let intersectionObserver = null
let motionMediaQuery = null

const markRectDirty = () => {
  rectDirty = true
}

const updateMousePosition = (e) => {
  if (!canvasRef.value) return
  if (rectDirty || !cachedRect) {
    cachedRect = canvasRef.value.getBoundingClientRect()
    rectDirty = false
  }
  mouseX = e.clientX - cachedRect.left
  mouseY = e.clientY - cachedRect.top
  isMouseActive = true
}

const handleMouseLeave = () => {
  mouseX = -1000
  mouseY = -1000
  isMouseActive = false
}

const handleContentEnter = () => {
  isHoveringContent = true
}

const handleContentLeave = () => {
  isHoveringContent = false
}

const drawStaticFormed = () => {
  if (!ctx || canvasWidth <= 0 || canvasHeight <= 0) return
  ctx.clearRect(0, 0, canvasWidth, canvasHeight)
  ctx.fillStyle = PARTICLE_COLOR
  ctx.beginPath()
  for (let i = 0; i < particleCount; i++) {
    const px = destXArr[i]
    const py = destYArr[i]
    const r = sizeArr[i]
    ctx.moveTo(px + r, py)
    ctx.arc(px, py, r, 0, TWO_PI)
  }
  ctx.fill()
}

const stopAnimation = () => {
  if (animationFrameId !== null) {
    cancelAnimationFrame(animationFrameId)
    animationFrameId = null
  }
  lastTimestamp = 0
}

const animateParticles = (timestamp) => {
  if (!isInViewport || !isPageVisible || prefersReducedMotion || !ctx) {
    animationFrameId = null
    lastTimestamp = 0
    return
  }

  // Normalisasi delta-time ke 60fps agar kecepatan konsisten di 60Hz/120Hz/144Hz
  const dt = lastTimestamp ? Math.min((timestamp - lastTimestamp) / 16.6667, 2) : 1
  lastTimestamp = timestamp

  const w = canvasWidth
  const h = canvasHeight
  const mx = mouseX
  const my = mouseY
  const hovering = isHoveringContent
  const mouseActive = isMouseActive

  const damping = Math.pow(FRICTION, dt)
  const wanderLerp = 1 - Math.pow(0.95, dt)
  const springStep = SPRING * dt
  const hoverRepulseScale = 15 * dt
  const wanderRepulseScale = 0.5 * dt

  if (mouseActive) {
    bucketCounts.fill(0)
  }

  ctx.clearRect(0, 0, w, h)

  // Batch seluruh partikel dalam 1 path & 1 draw call
  ctx.fillStyle = PARTICLE_COLOR
  ctx.beginPath()

  for (let i = 0; i < particleCount; i++) {
    let px = xArr[i]
    let py = yArr[i]
    let vx = vxArr[i]
    let vy = vyArr[i]

    if (hovering) {
      vx += (destXArr[i] - px) * springStep
      vy += (destYArr[i] - py) * springStep

      if (mouseActive) {
        const mdx = mx - px
        const mdy = my - py
        const distSq = mdx * mdx + mdy * mdy
        if (distSq < HOVER_REPULSE_RADIUS_SQ && distSq > 0.0001) {
          const dist = Math.sqrt(distSq)
          const force = (HOVER_REPULSE_RADIUS - dist) / HOVER_REPULSE_RADIUS
          const push = (force * hoverRepulseScale) / dist
          vx -= mdx * push
          vy -= mdy * push
        }
      }

      vx *= damping
      vy *= damping
    } else {
      vx += (wanderVxArr[i] - vx) * wanderLerp
      vy += (wanderVyArr[i] - vy) * wanderLerp

      if (px < 0) px = w
      else if (px > w) px = 0
      if (py < 0) py = h
      else if (py > h) py = 0

      if (mouseActive) {
        const mdx = mx - px
        const mdy = my - py
        const distSq = mdx * mdx + mdy * mdy
        if (distSq < WANDER_REPULSE_RADIUS_SQ && distSq > 0.0001) {
          const invDist = wanderRepulseScale / Math.sqrt(distSq)
          vx -= mdx * invDist
          vy -= mdy * invDist
        }
      }
    }

    px += vx * dt
    py += vy * dt

    xArr[i] = px
    yArr[i] = py
    vxArr[i] = vx
    vyArr[i] = vy

    const r = sizeArr[i]
    ctx.moveTo(px + r, py)
    ctx.arc(px, py, r, 0, TWO_PI)

    if (mouseActive) {
      const ldx = mx - px
      const ldy = my - py
      const lDistSq = ldx * ldx + ldy * ldy
      if (lDistSq < LINE_MAX_DIST_SQ) {
        const lDist = Math.sqrt(lDistSq)
        let b = (lDist * INV_BUCKET_WIDTH) | 0
        if (b >= LINE_BUCKET_COUNT) b = LINE_BUCKET_COUNT - 1
        bucketIndices[b][bucketCounts[b]++] = i
      }
    }
  }

  ctx.fill()

  // Batch garis koneksi mouse per tingkat transparansi (maks 8 stroke calls)
  if (mouseActive) {
    ctx.lineWidth = 0.5
    for (let b = 0; b < LINE_BUCKET_COUNT; b++) {
      const count = bucketCounts[b]
      if (count === 0) continue

      const indices = bucketIndices[b]
      ctx.beginPath()
      ctx.strokeStyle = LINE_STYLES[b]
      for (let j = 0; j < count; j++) {
        const idx = indices[j]
        ctx.moveTo(xArr[idx], yArr[idx])
        ctx.lineTo(mx, my)
      }
      ctx.stroke()
    }
  }

  animationFrameId = requestAnimationFrame(animateParticles)
}

const syncAnimationState = () => {
  if (prefersReducedMotion) {
    stopAnimation()
    drawStaticFormed()
    return
  }

  if (isInViewport && isPageVisible) {
    if (animationFrameId === null) {
      lastTimestamp = 0
      animationFrameId = requestAnimationFrame(animateParticles)
    }
  } else {
    stopAnimation()
  }
}

const handleVisibilityChange = () => {
  isPageVisible = !document.hidden
  syncAnimationState()
}

const handleReducedMotionChange = (e) => {
  prefersReducedMotion = e.matches
  syncAnimationState()
}

const initParticles = (force = false) => {
  const canvas = canvasRef.value
  const section = sectionRef.value
  if (!canvas || !section || !ctx) return

  const rect = section.getBoundingClientRect()
  const width = Math.round(rect.width || window.innerWidth)
  const height = Math.round(rect.height || window.innerHeight)

  if (width <= 0 || height <= 0) return
  if (!force && width === canvasWidth && height === canvasHeight) return

  canvasWidth = width
  canvasHeight = height
  cachedRect = rect
  rectDirty = false

  // Cap DPR di 2 agar tetap tajam di layar Retina tanpa overdraw berlebih di DPR 3x/4x
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  canvas.width = Math.round(width * dpr)
  canvas.height = Math.round(height * dpr)
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

  // Offscreen canvas khusus ekstraksi piksel teks (pakai willReadFrequently di sini saja)
  const offCanvas = document.createElement('canvas')
  offCanvas.width = width
  offCanvas.height = height
  const offCtx = offCanvas.getContext('2d', { willReadFrequently: true })

  const isMobile = window.innerWidth < 768
  const fontSize = isMobile ? height * 0.5 : height * 0.9

  offCtx.font = `300 ${fontSize}px sans-serif`
  offCtx.fillStyle = '#ffffff'
  offCtx.textAlign = 'center'
  offCtx.textBaseline = 'middle'

  const centerY = height / 2
  const gap = isMobile ? width * 0.42 : width * 0.3

  offCtx.fillText('{', width / 2 - gap, centerY)
  offCtx.fillText('}', width / 2 + gap, centerY)

  const data = offCtx.getImageData(0, 0, width, height).data
  // Lepaskan buffer offscreen secepat mungkin
  offCanvas.width = 0
  offCanvas.height = 0

  // Step tetap 6 di 1080p/1440p & 8 di mobile, otomatis proporsional pada layar 4K/ultrawide
  const step = isMobile ? 8 : Math.max(6, Math.round(width / 320))
  const coords = []

  for (let y = 0; y < height; y += step) {
    const rowOffset = y * width
    for (let x = 0; x < width; x += step) {
      if (data[(rowOffset + x) * 4 + 3] > 128) {
        coords.push(x, y)
      }
    }
  }

  particleCount = coords.length >> 1
  destXArr = new Float32Array(particleCount)
  destYArr = new Float32Array(particleCount)
  xArr = new Float32Array(particleCount)
  yArr = new Float32Array(particleCount)
  vxArr = new Float32Array(particleCount)
  vyArr = new Float32Array(particleCount)
  wanderVxArr = new Float32Array(particleCount)
  wanderVyArr = new Float32Array(particleCount)
  sizeArr = new Float32Array(particleCount)

  bucketIndices = Array.from({ length: LINE_BUCKET_COUNT }, () => new Uint16Array(particleCount))

  for (let i = 0; i < particleCount; i++) {
    destXArr[i] = coords[i * 2]
    destYArr[i] = coords[i * 2 + 1]
    xArr[i] = Math.random() * width
    yArr[i] = Math.random() * height
    vxArr[i] = 0
    vyArr[i] = 0
    wanderVxArr[i] = (Math.random() - 0.5) * 2
    wanderVyArr[i] = (Math.random() - 0.5) * 2
    sizeArr[i] = Math.random() * 1.5 + 0.5
  }

  if (prefersReducedMotion) {
    drawStaticFormed()
  }
}

onMounted(() => {
  nextTick(() => {
    const canvas = canvasRef.value
    const section = sectionRef.value
    if (!canvas || !section) return

    sectionEl = section
    contentEl = contentRef.value

    // Tanpa willReadFrequently di canvas utama agar akselerasi GPU tetap aktif
    ctx = canvas.getContext('2d')
    if (!ctx) return

    if (typeof window.matchMedia === 'function') {
      motionMediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
      prefersReducedMotion = motionMediaQuery.matches
      motionMediaQuery.addEventListener?.('change', handleReducedMotionChange)
    }

    initParticles(true)

    // Debounce ResizeObserver agar drag-resize tidak memicu rebuild partikel terus-menerus
    resizeObserver = new ResizeObserver(() => {
      rectDirty = true
      if (resizeTimerId !== null) clearTimeout(resizeTimerId)
      resizeTimerId = window.setTimeout(() => {
        resizeTimerId = null
        initParticles()
      }, 150)
    })
    resizeObserver.observe(sectionEl)

    // Pause animasi secara otomatis saat section berada di luar viewport
    if (typeof IntersectionObserver !== 'undefined') {
      intersectionObserver = new IntersectionObserver(
        (entries) => {
          isInViewport = entries[0]?.isIntersecting ?? false
          rectDirty = true
          syncAnimationState()
        },
        { rootMargin: '120px 0px' }
      )
      intersectionObserver.observe(sectionEl)
    } else {
      isInViewport = true
      syncAnimationState()
    }

    sectionEl.addEventListener('mousemove', updateMousePosition, { passive: true })
    sectionEl.addEventListener('mouseleave', handleMouseLeave, { passive: true })
    window.addEventListener('scroll', markRectDirty, { passive: true })
    document.addEventListener('visibilitychange', handleVisibilityChange)

    if (contentEl) {
      contentEl.addEventListener('mouseenter', handleContentEnter, { passive: true })
      contentEl.addEventListener('mouseleave', handleContentLeave, { passive: true })
    }
  })
})

onUnmounted(() => {
  stopAnimation()

  if (resizeTimerId !== null) {
    clearTimeout(resizeTimerId)
    resizeTimerId = null
  }

  if (resizeObserver) {
    resizeObserver.disconnect()
    resizeObserver = null
  }

  if (intersectionObserver) {
    intersectionObserver.disconnect()
    intersectionObserver = null
  }

  if (motionMediaQuery) {
    motionMediaQuery.removeEventListener?.('change', handleReducedMotionChange)
    motionMediaQuery = null
  }

  if (sectionEl) {
    sectionEl.removeEventListener('mousemove', updateMousePosition)
    sectionEl.removeEventListener('mouseleave', handleMouseLeave)
    sectionEl = null
  }

  if (contentEl) {
    contentEl.removeEventListener('mouseenter', handleContentEnter)
    contentEl.removeEventListener('mouseleave', handleContentLeave)
    contentEl = null
  }

  window.removeEventListener('scroll', markRectDirty)
  document.removeEventListener('visibilitychange', handleVisibilityChange)

  ctx = null
})
</script>

<template>
  <section ref="sectionRef" class="contact-section relative w-full min-h-[80vh] flex flex-col items-center justify-center px-6 py-24 bg-transparent border-t border-anti-light-gray/30">
    
    <canvas 
      ref="canvasRef" 
      class="absolute inset-0 w-full h-full pointer-events-none z-0"
    ></canvas>

    <div ref="contentRef" class="relative z-10 flex flex-col items-center w-full px-8 py-12 rounded-3xl">
      <h2 class="text-5xl md:text-7xl font-bold mb-8 text-center text-white">Mari Terhubung</h2>
      
      <p class="text-xl text-gray-400 max-w-2xl text-center mb-16 font-light drop-shadow-md pointer-events-none">
        Apakah Anda mencari arsitek cloud, devops engineer, atau full-stack developer, 
        saya selalu terbuka untuk mendiskusikan proyek dan peluang baru.
      </p>

      <a href="mailto:muhammadfazli@sainzlab.my.id" class="inline-block relative group">
        <div class="absolute -inset-1 bg-cyan-500/20 rounded-full blur-xl opacity-0 group-hover:opacity-100 transition-opacity duration-500 will-change-[opacity]"></div>
        
        <MagneticButton relative z-10>
          <span class="text-sm sm:text-lg md:text-3xl px-6 sm:px-8 py-3 md:py-4 block text-white font-medium tracking-wide">muhammadfazli@sainzcloud.my.id</span>
        </MagneticButton>
      </a>

      <div class="mt-32 flex gap-8 text-gray-500 text-sm tracking-widest uppercase">
        <a href="https://github.com/Sainzlab" class="social-link">GitHub</a>
        <a href="https://www.instagram.com/makkanbang_" class="social-link">Instagram</a>
        <a href="https://discord.com/users/.internetpositif" class="social-link">Discord</a>
      </div>
    </div>

  </section>
</template>

<style scoped>
.contact-section {
  background-color: #000000;
  background-image: radial-gradient(
    circle at center,
    rgba(10, 10, 10, 1) 0%,
    rgba(0, 0, 0, 1) 100%
  );
  contain: layout paint;
  outline: none;
  border: none;
}

canvas {
  display: block;
}

.social-link {
  transition: color 300ms cubic-bezier(0.4, 0, 0.2, 1), text-shadow 300ms cubic-bezier(0.4, 0, 0.2, 1);
}

.social-link:hover {
  color: #ffffff;
  text-shadow: 0 0 8px rgba(255, 255, 255, 0.5);
}
</style>