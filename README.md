<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Realistic Pac-Man WebGL</title>
  <style>
    body { margin: 0; overflow: hidden; background: #000; color: #fff; font-family: sans-serif; }
    #stamina { position: fixed; top: 10px; left: 10px; width: 200px; height: 20px; border: 2px solid #fff; }
    #stamina-bar { height: 100%; background: #4caf50; width: 100%; }
    #instructions { position: fixed; bottom: 10px; left: 10px; font-size: 14px; }
  </style>
</head>
<body>
  <div id="stamina"><div id="stamina-bar"></div></div>
  <div id="instructions">
    Move: WASD | Sprint: Shift
  </div>
  <script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.152.2/examples/js/controls/PointerLockControls.js"></script>
  <script src="main.js"></script>
</body>
</html>
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.module.js';
import { PointerLockControls } from 'https://cdn.jsdelivr.net/npm/three@0.152.2/examples/jsm/controls/PointerLockControls.js';

let scene, camera, renderer, controls;
let clock = new THREE.Clock();

const staminaBar = document.getElementById('stamina-bar');

init();
animate();

function init() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x000000);

  camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);

  renderer = new THREE.WebGLRenderer({antialias: true});
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.shadowMap.enabled = true;
  document.body.appendChild(renderer.domElement);

  // Lighting
  const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
  dirLight.position.set(5, 10, 7);
  dirLight.castShadow = true;
  scene.add(dirLight);

  const ambientLight = new THREE.AmbientLight(0x404040);
  scene.add(ambientLight);

  // Floor
  const floorGeometry = new THREE.PlaneGeometry(20, 20);
  const floorMaterial = new THREE.MeshStandardMaterial({color: 0x222222});
  const floor = new THREE.Mesh(floorGeometry, floorMaterial);
  floor.rotation.x = -Math.PI/2;
  floor.receiveShadow = true;
  scene.add(floor);

  // Maze walls (simple cubes)
  const wallGeometry = new THREE.BoxGeometry(1, 2, 1);
  const wallMaterial = new THREE.MeshStandardMaterial({color: 0x0033cc});
  const walls = [];

  const mazeLayout = [
    '####################',
    '#..................#',
    '#.####.#####.####..#',
    '#.#.............#..#',
    '#.#.####.###.###.#.#',
    '#.#.#..#.#.#...#.#.#',
    '#...##.#.#.###.#...#',
    '###.#..#.#.....#.#.#',
    '#...####.#####.#.#.#',
    '#...............#..#',
    '####################',
  ];

  for(let z=0; z < mazeLayout.length; z++) {
    for(let x=0; x < mazeLayout[z].length; x++) {
      if(mazeLayout[z][x] === '#') {
        const wall = new THREE.Mesh(wallGeometry, wallMaterial);
        wall.position.set(x - mazeLayout[z].length/2, 1, z - mazeLayout.length/2);
        wall.castShadow = true;
        wall.receiveShadow = true;
        scene.add(wall);
        walls.push(wall);
      }
    }
  }

  // Pac-Man (yellow sphere)
  const pacGeometry = new THREE.SphereGeometry(0.4, 32, 32);
  const pacMaterial = new THREE.MeshStandardMaterial({color: 0xffff00});
  const pacMan = new THREE.Mesh(pacGeometry, pacMaterial);
  pacMan.position.set(1 - mazeLayout[0].length/2, 0.4, 1 - mazeLayout.length/2);
  pacMan.castShadow = true;
  scene.add(pacMan);

  // Ghost (red sphere)
  const ghostGeometry = new THREE.SphereGeometry(0.4, 32, 32);
  const ghostMaterial = new THREE.MeshStandardMaterial({color: 0xff0000});
  const ghost = new THREE.Mesh(ghostGeometry, ghostMaterial);
  ghost.position.set(mazeLayout[0].length/2 - 2, 0.4, mazeLayout.length/2 - 2);
  ghost.castShadow = true;
  scene.add(ghost);

  // Controls (PointerLock for immersive WASD)
  controls = new PointerLockControls(camera, document.body);
  camera.position.set(pacMan.position.x, 1.5, pacMan.position.z + 3);
  controls.getObject().position.copy(pacMan.position);

  document.body.addEventListener('click', () => {
    controls.lock();
  });

  // Store game objects
  window.game = {
    pacMan,
    ghost,
    walls,
    controls,
  };

  // Movement and stamina variables
  window.game.stamina = 5;
  window.game.maxStamina = 5;
  window.game.sprintDrain = 1.5;
  window.game.sprintRecover = 1;
  window.game.speed = 3;
  window.game.sprintSpeed = 6;
}

function animate() {
  requestAnimationFrame(animate);

  const delta = clock.getDelta();

  if(!controls.isLocked) {
    renderer.render(scene, camera);
    return;
  }

  // Pac-Man movement input
  const moveForward = window.game.controls.moveForward || false;
  const moveBackward = window.game.controls.moveBackward || false;
  const moveLeft = window.game.controls.moveLeft || false;
  const moveRight = window.game.controls.moveRight || false;
  const sprint = window.game.controls.sprint || false;

  const velocity = new THREE.Vector3();

  if(sprint && window.game.stamina > 0) {
    window.game.stamina -= window.game.sprintDrain * delta;
    if(window.game.stamina < 0) window.game.stamina = 0;
    velocity.multiplyScalar(window.game.sprintSpeed);
  } else {
    window.game.stamina += window.game.sprintRecover * delta;
    if(window.game.stamina > window.game.maxStamina) window.game.stamina = window.game.maxStamina;
    velocity.multiplyScalar(window.game.speed);
  }

  const direction = new THREE.Vector3();
  if(moveForward) direction.z -= 1;
  if(moveBackward) direction.z += 1;
  if(moveLeft) direction.x -= 1;
  if(moveRight) direction.x += 1;
  direction.normalize();

  velocity.copy(direction);

  // Update Pac-Man position & collision simple check
  const nextPos = window.game.pacMan.position.clone().add(velocity.multiplyScalar(delta));

  if(!collidesWithWalls(nextPos, window.game.walls)) {
    window.game.pacMan.position.copy(nextPos);
  }

  // Update camera follow
  const camTarget = window.game.pacMan.position.clone().add(new THREE.Vector3(0, 1.5, 3));
  camera.position.lerp(camTarget, 0.1);
  camera.lookAt(window.game.pacMan.position);

  // Update stamina UI
  staminaBar.style.width = `${(window.game.stamina / window.game.maxStamina) * 100}%`;

  // Simple ghost chasing Pac-Man (basic direct movement)
  chaseGhost(delta);

  renderer.render(scene, camera);
}

function collidesWithWalls(pos, walls) {
  for(let wall of walls) {
    const dist = wall.position.distanceTo(pos);
    if(dist < 0.75) return true;
  }
  return false;
}

function chaseGhost(delta) {
  const ghost = window.game.ghost;
  const pacPos = window.game.pacMan.position;
  const direction = pacPos.clone().sub(ghost.position);
  const dist = direction.length();
  if(dist > 0.5) {
    direction.normalize();
    ghost.position.add(direction.multiplyScalar(delta * 2)); // Ghost speed 2 units/sec
  }
}

// Movement controls input handling
(function setupControls() {
  const controls = window.game?.controls;
  if(!controls) return;

  controls.moveForward = false;
  controls.moveBackward = false;
  controls.moveLeft = false;
  controls.moveRight = false;
  controls.sprint = false;

  window.addEventListener('keydown', (e) => {
    switch(e.code) {
      case 'KeyW': controls.moveForward = true; break;
      case 'KeyS': controls.moveBackward = true; break;
      case 'KeyA': controls.moveLeft = true; break;
      case 'KeyD': controls.moveRight = true; break;
      case 'ShiftLeft': controls.sprint = true; break;
    }
  });

  window.addEventListener('keyup', (e) => {
    switch(e.code) {
      case 'KeyW': controls.moveForward = false; break;
      case 'KeyS': controls.moveBackward = false; break;
      case 'KeyA': controls.moveLeft = false; break;
      case 'KeyD': controls.moveRight = false; break;
      case 'ShiftLeft': controls.sprint = false; break;
    }
  });
})();

