<script>
  // Foto de producto a pantalla completa con zoom: pellizcar, doble toque, rueda del ratón o botones, y arrastrar para mover
  import { X, ZoomIn, ZoomOut } from '@lucide/svelte'

  let { src, alt, onclose } = $props()
  let dlg
  let box
  let scale = $state(1)
  let x = $state(0)
  let y = $state(0)
  let loaded = $state(false)
  const MAX = 5
  const opener = document.activeElement

  $effect(() => {
    dlg.showModal()
    return () => opener?.focus?.()
  })

  // Mantener la foto dentro de la pantalla al moverla
  function clamp() {
    if (scale <= 1) {
      scale = 1
      x = 0
      y = 0
      return
    }
    const r = box.getBoundingClientRect()
    const mx = ((scale - 1) * r.width) / 2
    const my = ((scale - 1) * r.height) / 2
    x = Math.max(-mx, Math.min(mx, x))
    y = Math.max(-my, Math.min(my, y))
  }
  // Zoom hacia un punto (el que se pellizca o se toca)
  function zoomAt(next, cx, cy) {
    const r = box.getBoundingClientRect()
    const ox = cx - (r.left + r.width / 2)
    const oy = cy - (r.top + r.height / 2)
    const n = Math.max(1, Math.min(MAX, next))
    x = ox - ((ox - x) * n) / scale
    y = oy - ((oy - y) * n) / scale
    scale = n
    clamp()
  }

  const pts = new Map()
  let start = null
  let lastTap = 0
  function down(e) {
    box.setPointerCapture(e.pointerId)
    pts.set(e.pointerId, { x: e.clientX, y: e.clientY })
    if (pts.size === 2) {
      const [a, b] = [...pts.values()]
      start = { d: Math.hypot(a.x - b.x, a.y - b.y), scale, cx: (a.x + b.x) / 2, cy: (a.y + b.y) / 2 }
    } else {
      start = { px: e.clientX, py: e.clientY, x, y }
      const now = Date.now()
      if (now - lastTap < 300) zoomAt(scale > 1 ? 1 : 2.5, e.clientX, e.clientY)
      lastTap = now
    }
  }
  function move(e) {
    if (!pts.has(e.pointerId)) return
    pts.set(e.pointerId, { x: e.clientX, y: e.clientY })
    if (pts.size === 2 && start?.d) {
      const [a, b] = [...pts.values()]
      zoomAt((start.scale * Math.hypot(a.x - b.x, a.y - b.y)) / start.d, start.cx, start.cy)
    } else if (pts.size === 1 && start?.px != null && scale > 1) {
      x = start.x + e.clientX - start.px
      y = start.y + e.clientY - start.py
      clamp()
    }
  }
  function up(e) {
    pts.delete(e.pointerId)
    start = pts.size === 1 ? { px: [...pts.values()][0].x, py: [...pts.values()][0].y, x, y } : null
  }
  function wheel(e) {
    e.preventDefault()
    zoomAt(scale * (e.deltaY < 0 ? 1.2 : 1 / 1.2), e.clientX, e.clientY)
  }
  function step(f) {
    const r = box.getBoundingClientRect()
    zoomAt(scale * f, r.left + r.width / 2, r.top + r.height / 2)
  }
</script>

<dialog bind:this={dlg} class="zoom" aria-label={`Foto: ${alt}`} oncancel={(e) => (e.preventDefault(), onclose())}>
  <div class="bar">
    <p class="name">{alt}</p>
    <button class="ib" onclick={onclose} aria-label="Cerrar la foto"><X size={26} aria-hidden="true" /></button>
  </div>
  <div class="stage" bind:this={box} onpointerdown={down} onpointermove={move} onpointerup={up} onpointercancel={up} onwheel={wheel} role="img" aria-label={alt}>
    {#if !loaded}<span class="load" aria-hidden="true"></span>{/if}
    <img {src} alt="" draggable="false" onload={() => (loaded = true)} style={`transform: translate(${x}px, ${y}px) scale(${scale})`} class:moving={pts.size > 0} />
  </div>
  <div class="tools">
    <button class="ib" onclick={() => step(1 / 1.5)} disabled={scale <= 1} aria-label="Alejar"><ZoomOut size={24} aria-hidden="true" /></button>
    <span class="hint">Pellizca o toca dos veces para ampliar</span>
    <button class="ib" onclick={() => step(1.5)} disabled={scale >= MAX} aria-label="Acercar"><ZoomIn size={24} aria-hidden="true" /></button>
  </div>
</dialog>

<style>
  .zoom {
    width: 100vw;
    max-width: 100vw;
    height: 100dvh;
    max-height: 100dvh;
    margin: 0;
    padding: env(safe-area-inset-top) 0 env(safe-area-inset-bottom);
    border-radius: 0;
    background: #0d110e;
    color: #f2efe7;
    display: grid;
    grid-template-rows: auto 1fr auto;
    animation: fade 0.2s ease-out;
  }
  .zoom::backdrop {
    background: #0d110e;
  }
  @keyframes fade {
    from {
      opacity: 0;
    }
  }
  .bar,
  .tools {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
  }
  .name {
    flex: 1;
    min-width: 0;
    font-weight: 650;
    line-height: 1.25;
  }
  .tools {
    justify-content: space-between;
  }
  .hint {
    font-size: 0.85rem;
    opacity: 0.75;
    text-align: center;
  }
  .ib {
    flex: none;
    display: grid;
    place-items: center;
    width: 48px;
    height: 48px;
    border: 0;
    border-radius: 999px;
    background: rgb(255 255 255 / 0.12);
    color: inherit;
    cursor: pointer;
  }
  .ib:disabled {
    opacity: 0.35;
  }
  .stage {
    position: relative;
    overflow: hidden;
    display: grid;
    place-items: center;
    touch-action: none;
    background: #fff;
    margin: 0 12px;
    border-radius: 18px;
  }
  img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
    user-select: none;
    transform-origin: center;
    transition: transform 0.18s ease-out;
    will-change: transform;
  }
  img.moving {
    transition: none;
  }
  .load {
    position: absolute;
    width: 36px;
    height: 36px;
    border: 3px solid #d8ddd9;
    border-top-color: #2f8f46;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }
  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }
  @media (prefers-reduced-motion: reduce) {
    img {
      transition: none;
    }
  }
</style>
