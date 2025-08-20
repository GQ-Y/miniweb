<template>
  <div class="particle-background">
    <canvas
      ref="canvasRef"
      class="w-full h-full absolute top-0 left-0 touch-none"
      aria-label="Interactive particle effect background"
    />
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

const canvasRef = ref<HTMLCanvasElement>()
const mousePosition = ref({ x: 0, y: 0 })
const isTouching = ref(false)
const isMobile = ref(false)

interface Particle {
  x: number
  y: number
  baseX: number
  baseY: number
  size: number
  color: string
  scatteredColor: string
  life: number
  isBuildAI: boolean
}

let particles: Particle[] = []
let textImageData: ImageData | null = null
let animationFrameId: number

function updateCanvasSize() {
  if (!canvasRef.value) {
    return
  }

  const canvas = canvasRef.value
  // 只占用左侧区域
  canvas.width = window.innerWidth * 0.6
  canvas.height = window.innerHeight
  isMobile.value = window.innerWidth < 768
}

function createTextImage(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement) {
  ctx.fillStyle = 'white'
  ctx.save()

  const fontSize = isMobile.value ? 48 : 96
  const fontWeight = 'bold'
  ctx.font = `${fontWeight} ${fontSize}px Arial, sans-serif`
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'

  const centerX = canvas.width / 2
  const centerY = canvas.height / 2

  // 绘制登录页面的文字
  const text = 'MINE ADMIN'
  ctx.fillText(text, centerX, centerY)

  ctx.restore()

  textImageData = ctx.getImageData(0, 0, canvas.width, canvas.height)
  ctx.clearRect(0, 0, canvas.width, canvas.height)

  return 1
}

function createParticle(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement, _scale: number): Particle | null {
  if (!textImageData) {
    return null
  }

  const data = textImageData.data

  for (let attempt = 0; attempt < 100; attempt++) {
    const x = Math.floor(Math.random() * canvas.width)
    const y = Math.floor(Math.random() * canvas.height)

    if (data[(y * canvas.width + x) * 4 + 3] > 128) {
      const centerX = canvas.width / 2
      const isBuildAI = x >= centerX
      return {
        x,
        y,
        baseX: x,
        baseY: y,
        size: Math.random() * 1 + 0.5,
        color: 'white',
        scatteredColor: isBuildAI ? '#00D4FF' : '#FF6B35',
        isBuildAI,
        life: Math.random() * 100 + 50,
      }
    }
  }

  return null
}

function createInitialParticles(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement, scale: number) {
  const baseParticleCount = 7000
  const particleCount = Math.floor(baseParticleCount * Math.sqrt((canvas.width * canvas.height) / (1920 * 1080)))

  for (let i = 0; i < particleCount; i++) {
    const particle = createParticle(ctx, canvas, scale)
    if (particle) {
      particles.push(particle)
    }
  }
}

function animate(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement, scale: number) {
  ctx.clearRect(0, 0, canvas.width, canvas.height)
  // 使用全黑背景
  ctx.fillStyle = 'rgba(0, 0, 0, 0.1)'
  ctx.fillRect(0, 0, canvas.width, canvas.height)

  const { x: mouseX, y: mouseY } = mousePosition.value
  const maxDistance = 240

  for (let i = 0; i < particles.length; i++) {
    const p = particles[i]
    const dx = mouseX - p.x
    const dy = mouseY - p.y
    const distance = Math.sqrt(dx * dx + dy * dy)

    if (distance < maxDistance && (isTouching.value || !('ontouchstart' in window))) {
      const force = (maxDistance - distance) / maxDistance
      const angle = Math.atan2(dy, dx)
      const moveX = Math.cos(angle) * force * 60
      const moveY = Math.sin(angle) * force * 60
      p.x = p.baseX - moveX
      p.y = p.baseY - moveY

      ctx.fillStyle = p.scatteredColor
    } else {
      p.x += (p.baseX - p.x) * 0.1
      p.y += (p.baseY - p.y) * 0.1
      ctx.fillStyle = 'white'
    }

    ctx.fillRect(p.x, p.y, p.size, p.size)

    p.life--
    if (p.life <= 0) {
      const newParticle = createParticle(ctx, canvas, scale)
      if (newParticle) {
        particles[i] = newParticle
      } else {
        particles.splice(i, 1)
        i--
      }
    }
  }

  const baseParticleCount = 7000
  const targetParticleCount = Math.floor(
    baseParticleCount * Math.sqrt((canvas.width * canvas.height) / (1920 * 1080)),
  )
  while (particles.length < targetParticleCount) {
    const newParticle = createParticle(ctx, canvas, scale)
    if (newParticle) {
      particles.push(newParticle)
    }
  }

  animationFrameId = requestAnimationFrame(() => animate(ctx, canvas, scale))
}

function handleResize() {
  if (!canvasRef.value) {
    return
  }

  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')
  if (!ctx) {
    return
  }

  updateCanvasSize()
  const newScale = createTextImage(ctx, canvas)
  particles = []
  createInitialParticles(ctx, canvas, newScale)
}

function handleMove(x: number, y: number) {
  // 调整鼠标位置以匹配canvas的位置
  const canvas = canvasRef.value
  if (canvas) {
    const rect = canvas.getBoundingClientRect()
    mousePosition.value = {
      x: x - rect.left,
      y: y - rect.top
    }
  }
}

function handleMouseMove(e: MouseEvent) {
  handleMove(e.clientX, e.clientY)
}

function handleTouchMove(e: TouchEvent) {
  if (e.touches.length > 0) {
    e.preventDefault()
    handleMove(e.touches[0].clientX, e.touches[0].clientY)
  }
}

function handleTouchStart() {
  isTouching.value = true
}

function handleTouchEnd() {
  isTouching.value = false
  mousePosition.value = { x: 0, y: 0 }
}

function handleMouseLeave() {
  if (!('ontouchstart' in window)) {
    mousePosition.value = { x: 0, y: 0 }
  }
}

onMounted(() => {
  if (!canvasRef.value) {
    return
  }

  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')
  if (!ctx) {
    return
  }

  updateCanvasSize()

  const scale = createTextImage(ctx, canvas)
  createInitialParticles(ctx, canvas, scale)
  animate(ctx, canvas, scale)

  window.addEventListener('resize', handleResize)
  canvas.addEventListener('mousemove', handleMouseMove)
  canvas.addEventListener('touchmove', handleTouchMove, { passive: false })
  canvas.addEventListener('mouseleave', handleMouseLeave)
  canvas.addEventListener('touchstart', handleTouchStart)
  canvas.addEventListener('touchend', handleTouchEnd)
})

onUnmounted(() => {
  if (!canvasRef.value) {
    return
  }

  const canvas = canvasRef.value

  window.removeEventListener('resize', handleResize)
  canvas.removeEventListener('mousemove', handleMouseMove)
  canvas.removeEventListener('touchmove', handleTouchMove)
  canvas.removeEventListener('mouseleave', handleMouseLeave)
  canvas.removeEventListener('touchstart', handleTouchStart)
  canvas.removeEventListener('touchend', handleTouchEnd)

  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
  }
})
</script>

<style scoped>
.particle-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 60%;
  height: 100%;
  z-index: 0;
  background: #000000;
}

@media (max-width: 1024px) {
  .particle-background {
    width: 100%;
  }
}
</style>
