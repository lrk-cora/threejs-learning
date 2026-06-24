<template>
  <div id="three-box"></div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

let scene, camera, renderer, cube

// 页面挂载完成初始化3D场景
onMounted(() => {
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(75, window.innerWidth, window.innerHeight, 0.1, 1000)
  renderer = new THREE.WebGLRenderer()

  renderer.setSize(window.innerWidth, window.innerHeight)
  document.getElementById('three-box').appendChild(renderer.domElement)

  // 创建立方体
  const geometry = new THREE.BoxGeometry(1, 1, 1)
  const material = new THREE.MeshBasicMaterial({ color: 0x00ee66 })
  cube = new THREE.Mesh(geometry, material)
  scene.add(cube)

  camera.position.z = 5

  // 动画旋转
  function animate() {
    requestAnimationFrame(animate)
    cube.rotation.x += 0.01
    cube.rotation.y += 0.01
    renderer.render(scene, camera)
  }
  animate()

  // 窗口自适应
  window.addEventListener('resize', resizeFn)
})

// 窗口缩放
const resizeFn = () => {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}

// 组件销毁释放资源
onUnmounted(() => {
  window.removeEventListener('resize', resizeFn)
  renderer.dispose()
})
</script>

<style scoped>
#three-box {
  width: 100vw;
  height: 100vh;
  margin: 0;
  padding: 0;
}
</style>