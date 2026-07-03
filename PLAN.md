# AR Educational Species App - Detailed Project Plan
**Stack:** Quasar Framework + Three.js + 8th Wall  
**Version:** 1.0  
**Last Updated:** 2025  

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Technical Stack](#2-technical-stack)
3. [System Architecture](#3-system-architecture)
4. [Project Structure](#4-project-structure)
5. [Phase 1: Foundation & 3D Viewer](#5-phase-1-foundation--3d-viewer)
6. [Phase 2: Offline & Sync](#6-phase-2-offline--sync)
7. [Phase 3: AR Features](#7-phase-3-ar-features)
8. [Phase 4: Optimization](#8-phase-4-optimization)
9. [Phase 5: Testing & Deployment](#9-phase-5-testing--deployment)
10. [Database Schema](#10-database-schema)
11. [API Design](#11-api-design)
12. [Performance Benchmarks](#12-performance-benchmarks)
13. [Risk Register](#13-risk-register)
14. [Timeline & Milestones](#14-timeline--milestones)

---

## 1. Project Overview

### 1.1 Purpose
An educational web and mobile application that renders
interactive 3D species models with AR capabilities,
designed for students and educators.

### 1.2 Target Users
- Primary   : Students (Age 10-18)
- Secondary : Teachers / Educators
- Tertiary  : General Public / Nature Enthusiasts

### 1.3 Core Features
| # | Feature                        | Priority | Platform        |
|---|-------------------------------|----------|-----------------|
| 1 | 3D Species Model Viewer        | P0       | Web + Mobile    |
| 2 | Interactive Annotations/Pins   | P0       | Web + Mobile    |
| 3 | AR Surface Detection           | P0       | Mobile          |
| 4 | AR Image Tracking              | P0       | Mobile          |
| 5 | Offline Mode                   | P0       | Mobile          |
| 6 | Background Sync                | P1       | Mobile          |
| 7 | Species Catalog                | P1       | Web + Mobile    |
| 8 | Educational Quiz Mode          | P2       | Web + Mobile    |
| 9 | Teacher Dashboard              | P2       | Web             |

### 1.4 Success Metrics
- App loads 3D model under 3 seconds on mid-range device
- AR tracking accuracy > 90%
- Offline functionality covers 100% of core features
- App runs at minimum 30 FPS on low-end devices
- Crash rate < 0.5%

---

## 2. Technical Stack

### 2.1 Core Technologies
Framework       : Quasar Framework v2 (Vue 3 + Vite)
3D Engine       : Three.js r158+
AR Engine       : 8th Wall (Web AR)
Mobile Bridge   : Capacitor v5
Language        : TypeScript
State Mgmt      : Pinia v2

### 2.2 Supporting Libraries
3D & AR
├── three                     # 3D rendering engine
├── @types/three              # TypeScript types
├── three/examples/jsm        # OrbitControls, CSS2DRenderer
├── draco3d                   # 3D model compression
├── @google/model-viewer       # Fallback 3D viewer
└── 8thwall-web               # AR engine (licensed)
Offline & Storage
├── dexie                     # IndexedDB wrapper
├── dexie-cloud-addon         # Cloud sync (optional)
├── @capacitor/filesystem     # Native file storage
├── @capacitor/network        # Network detection
├── @capacitor/preferences    # Key-value storage
└── workbox-webpack-plugin    # PWA service worker
UI & UX
├── quasar                    # UI component framework
├── @quasar/extras            # Icons, fonts
├── vue-i18n                  # Internationalization
├── @vueuse/core              # Vue composable utilities
└── gsap                      # Animation library
Data & API
├── axios                     # HTTP client
├── pinia                     # State management
├── pinia-plugin-persistedstate # State persistence
├── zod                       # Schema validation
└── @tanstack/vue-query       # Server state management
Testing
├── vitest                    # Unit testing
├── @vue/test-utils           # Component testing
├── cypress                   # E2E testing
├── playwright                # Cross-browser testing
└── @capacitor/testing        # Mobile testing

### 2.3 Backend Stack 
Runtime         : Unknown
Framework       : Unknown
Database        : Unknown
File Storage    : Unknown
CDN             : Unknown
Auth            : Unknown
Deployment      : Unknown

### 2.4 Development Tools
IDE             : VS Code
Version Control : Git + GitHub/GitLab
CI/CD           : GitHub Actions
Code Quality    : ESLint + Prettier + Husky
API Testing     : Postman / Thunder Client
3D Modeling     : Blender (model preparation)
Compression     : gltf-pipeline (DRACO)

---

## 3. System Architecture

### 3.1 High-Level Architecture
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                             │
│                                                              │
│  ┌──────────────────────┐    ┌────────────────────────────┐ │
│  │    WEB (Browser)     │    │   MOBILE (iOS / Android)   │ │
│  │                      │    │                            │ │
│  │  Quasar SPA/PWA      │    │  Quasar + Capacitor        │ │
│  │  Chrome/Firefox/     │    │  Native App                │ │
│  │  Safari              │    │  App Store / Play Store    │ │
│  └──────────┬───────────┘    └────────────┬───────────────┘ │
│             │                             │                  │
│  ┌──────────▼─────────────────────────────▼───────────────┐ │
│  │               QUASAR APPLICATION CORE                   │ │
│  │                    (Vue 3 + TypeScript)                  │ │
│  │                                                          │ │
│  │  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │ │
│  │  │   Router    │  │  Pinia Store │  │  i18n/Config  │  │ │
│  │  │ Vue Router  │  │  + Persist   │  │               │  │ │
│  │  └─────────────┘  └──────────────┘  └───────────────┘  │ │
│  └──────────────────────────────────────────────────────── ┘ │
│                                                              │
│  ┌───────────────────┐  ┌────────────────────────────────┐  │
│  │   3D ENGINE       │  │          AR ENGINE             │  │
│  │                   │  │                                │  │
│  │  Three.js         │  │  8th Wall                      │  │
│  │  ├ GLTF Loader    │  │  ├ World Tracking              │  │
│  │  ├ OrbitControls  │  │  ├ Surface Detection           │  │
│  │  ├ CSS2DRenderer  │  │  ├ Image Tracking              │  │
│  │  ├ LOD System     │  │  └ Camera Pipeline             │  │
│  │  ├ Raycaster      │  │                                │  │
│  │  └ DRACO Decoder  │  └────────────────────────────────┘  │
│  └───────────────────┘                                       │
│                                                              │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                  OFFLINE LAYER                           │ │
│  │                                                          │ │
│  │  ┌────────────┐  ┌──────────────┐  ┌─────────────────┐  │ │
│  │  │  Dexie.js  │  │  Capacitor   │  │  Workbox / SW   │  │ │
│  │  │  IndexedDB │  │  Filesystem  │  │  Cache Strategy │  │ │
│  │  └────────────┘  └──────────────┘  └─────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
│
HTTPS / REST API
│
┌─────────────────────────────────────────────────────────────┐
│                     SERVER LAYER                             │
│                                                              │
│  ┌──────────────────┐  ┌───────────────┐  ┌──────────────┐ │
│  │   API Server     │  │  File Storage │  │     CDN      │ │
│  │   Express /      │  │  AWS S3 /     │  │  Cloudflare  │ │
│  │   Fastify        │  │  R2           │  │  (3D Models) │ │
│  └────────┬─────────┘  └───────────────┘  └──────────────┘ │
│           │                                                  │
│  ┌────────▼─────────┐                                       │
│  │   PostgreSQL     │                                       │
│  │   Database       │                                       │
│  │   ├ Species      │                                       │
│  │   ├ Annotations  │                                       │
│  │   ├ Users        │                                       │
│  │   └ SyncQueue    │                                       │
│  └──────────────────┘                                       │
└─────────────────────────────────────────────────────────────┘

### 3.2 Data Flow Architecture
User Action
│
▼
Quasar Component (Vue 3)
│
├──► Pinia Store (State)
│         │
│         ├──► IndexedDB (Offline)
│         │         │
│         │         └──► Sync Queue
│         │                   │
│         │              Online Check
│         │                   │
│         │              API Server ──► PostgreSQL
│         │
│         └──► Three.js Scene
│                   │
│                   ├──► 3D Model Render
│                   ├──► Annotation Pins
│                   └──► AR Overlay (8th Wall)
│
└──► Capacitor Native APIs
├── Filesystem
├── Network
└── Camera (AR)

---

## 4. Project Structure
species-ar-app/
│
├── src/
│   ├── assets/
│   │   ├── models/                    # Bundled fallback models
│   │   │   ├── frog/
│   │   │   │   ├── frog_high.glb
│   │   │   │   ├── frog_med.glb
│   │   │   │   └── frog_low.glb
│   │   │   └── placeholder.glb
│   │   ├── images/
│   │   │   └── ar-targets/            # 8th Wall image targets
│   │   └── icons/
│   │
│   ├── boot/                          # Quasar boot files
│   │   ├── axios.ts                   # HTTP client setup
│   │   ├── pinia.ts                   # State management setup
│   │   ├── i18n.ts                    # Internationalization
│   │   └── capacitor.ts               # Native plugins init
│   │
│   ├── components/
│   │   ├── viewer/
│   │   │   ├── SpeciesViewer.vue      # Main 3D viewer
│   │   │   ├── ViewerControls.vue     # Zoom/rotate buttons
│   │   │   ├── AnnotationPin.vue      # 3D pin component
│   │   │   ├── AnnotationPanel.vue    # Side panel metadata
│   │   │   └── ModelLoader.vue        # Loading state
│   │   │
│   │   ├── ar/
│   │   │   ├── ARViewer.vue           # AR mode container
│   │   │   ├── ARSurface.vue          # Surface detection UI
│   │   │   ├── ARImageTarget.vue      # Image tracking UI
│   │   │   ├── AROverlay.vue          # AR UI overlay
│   │   │   └── ARNotSupported.vue     # Fallback component
│   │   │
│   │   ├── catalog/
│   │   │   ├── SpeciesCatalog.vue     # Species grid/list
│   │   │   ├── SpeciesCard.vue        # Individual card
│   │   │   ├── SpeciesFilter.vue      # Filter/search
│   │   │   └── CategoryChips.vue      # Category filter
│   │   │
│   │   ├── offline/
│   │   │   ├── OfflineBanner.vue      # Offline indicator
│   │   │   ├── SyncStatus.vue         # Sync progress
│   │   │   └── DownloadManager.vue    # Model download UI
│   │   │
│   │   └── common/
│   │       ├── AppHeader.vue
│   │       ├── AppNav.vue
│   │       ├── LoadingScreen.vue
│   │       └── ErrorBoundary.vue
│   │
│   ├── composables/                   # Vue 3 composables
│   │   ├── useThreeJS.ts              # Three.js setup
│   │   ├── useModelLoader.ts          # GLTF model loading
│   │   ├── useAnnotations.ts          # Pin management
│   │   ├── useOrbitControls.ts        # Camera controls
│   │   ├── useAR.ts                   # 8th Wall AR
│   │   ├── useOffline.ts              # Offline detection
│   │   ├── useSync.ts                 # Data sync logic
│   │   ├── useDeviceTier.ts           # Device capability
│   │   └── useModelCache.ts           # Model caching
│   │
│   ├── stores/                        # Pinia stores
│   │   ├── speciesStore.ts            # Species data
│   │   ├── annotationStore.ts         # Annotations
│   │   ├── viewerStore.ts             # 3D viewer state
│   │   ├── arStore.ts                 # AR state
│   │   ├── offlineStore.ts            # Offline queue
│   │   ├── userStore.ts               # User auth
│   │   └── syncStore.ts               # Sync status
│   │
│   ├── services/                      # Business logic
│   │   ├── api/
│   │   │   ├── speciesApi.ts          # Species endpoints
│   │   │   ├── annotationApi.ts       # Annotation endpoints
│   │   │   └── authApi.ts             # Auth endpoints
│   │   │
│   │   ├── db/
│   │   │   ├── database.ts            # Dexie setup
│   │   │   ├── speciesDb.ts           # Species local DB
│   │   │   ├── annotationDb.ts        # Annotation local DB
│   │   │   └── syncQueue.ts           # Offline queue DB
│   │   │
│   │   ├── three/
│   │   │   ├── SceneManager.ts        # Three.js scene
│   │   │   ├── ModelManager.ts        # Model load/unload
│   │   │   ├── AnnotationManager.ts   # 3D pins
│   │   │   ├── LightingManager.ts     # Scene lighting
│   │   │   ├── LODManager.ts          # Level of detail
│   │   │   └── RendererManager.ts     # WebGL renderer
│   │   │
│   │   └── ar/
│   │       ├── ARManager.ts           # 8th Wall setup
│   │       ├── SurfaceTracker.ts      # Surface detection
│   │       └── ImageTracker.ts        # Image tracking
│   │
│   ├── pages/
│   │   ├── IndexPage.vue              # Home / Dashboard
│   │   ├── CatalogPage.vue            # Species catalog
│   │   ├── SpeciesDetailPage.vue      # 3D viewer page
│   │   ├── ARPage.vue                 # AR experience
│   │   ├── DownloadsPage.vue          # Offline downloads
│   │   ├── LoginPage.vue              # Authentication
│   │   └── ErrorNotFound.vue          # 404 page
│   │
│   ├── layouts/
│   │   ├── MainLayout.vue             # Default layout
│   │   ├── ARLayout.vue               # Full-screen AR
│   │   └── AuthLayout.vue             # Auth pages
│   │
│   ├── router/
│   │   ├── index.ts
│   │   └── routes.ts
│   │
│   ├── types/                         # TypeScript types
│   │   ├── species.types.ts
│   │   ├── annotation.types.ts
│   │   ├── ar.types.ts
│   │   ├── sync.types.ts
│   │   └── device.types.ts
│   │
│   └── utils/
│       ├── deviceDetect.ts            # Device capability check
│       ├── modelOptimizer.ts          # Runtime optimization
│       ├── syncManager.ts             # Sync utilities
│       └── logger.ts                  # App logging
│
├── public/
│   ├── models/                        # Static 3D models
│   └── ar-targets/                    # 8th Wall targets
│
├── android/                           # Capacitor Android
├── ios/                               # Capacitor iOS
│
├── capacitor.config.ts                # Capacitor config
├── quasar.config.js                   # Quasar config
├── vite.config.ts                     # Vite config
├── tsconfig.json
└── package.json

---

## 5. Phase 1: Foundation & 3D Viewer

### 5.1 Sprint 1.1 - Project Setup (Week 1)

#### Tasks
[ ] 1.1.1 Initialize Quasar project with TypeScript
[ ] 1.1.2 Configure Capacitor for iOS and Android
[ ] 1.1.3 Setup ESLint + Prettier + Husky
[ ] 1.1.4 Configure Vite for Three.js optimization
[ ] 1.1.5 Setup Pinia with persist plugin
[ ] 1.1.6 Create base project structure
[ ] 1.1.7 Configure environment variables
[ ] 1.1.8 Setup GitHub Actions CI/CD pipeline
[ ] 1.1.9 Configure HTTPS for local development

#### Code: Project Initialization
```bash
# 1. Create Quasar project
npm create quasar@latest species-ar-app
# Select: Vue 3, TypeScript, Vite, Pinia, Vue Router

cd species-ar-app

# 2. Add Capacitor
npm install @capacitor/core @capacitor/cli
npx cap init "Species AR" "com.edu.speciesar"

# 3. Add platforms
npm install @capacitor/android @capacitor/ios
npx cap add android
npx cap add ios

# 4. Install core dependencies
npm install three @types/three
npm install dexie
npm install axios zod
npm install @vueuse/core
npm install gsap
npm install pinia-plugin-persistedstate

# 5. Install Capacitor plugins
npm install @capacitor/filesystem
npm install @capacitor/network
npm install @capacitor/preferences
npm install @capacitor/camera

# 6. Dev dependencies
npm install -D vitest @vue/test-utils
npm install -D cypress


Code: Quasar Config
// quasar.config.js
module.exports = configure(function (ctx) {
  return {
    framework: {
      plugins: [
        'Notify',
        'Dialog',
        'Loading',
        'LocalStorage'
      ],
      config: {
        notify: { position: 'top' }
      }
    },

    build: {
      vueRouterMode: 'history',
      vitePlugins: [
        ['vite-plugin-checker', {
          vueTsc: { tsconfigPath: 'tsconfig.json' }
        }]
      ],
      // Externalize Three.js chunks for better caching
      extendViteConf(viteConf) {
        viteConf.build.rollupOptions = {
          output: {
            manualChunks: {
              'three-core': ['three'],
              'three-examples': [
                'three/examples/jsm/controls/OrbitControls',
                'three/examples/jsm/loaders/GLTFLoader',
                'three/examples/jsm/loaders/DRACOLoader',
                'three/examples/jsm/renderers/CSS2DRenderer'
              ]
            }
          }
        };
      }
    },

    pwa: {
      workboxMode: 'generateSW',
      workboxOptions: {
        skipWaiting: true,
        clientsClaim: true,
        runtimeCaching: [
          {
            urlPattern: /\.glb$/,
            handler: 'CacheFirst',
            options: {
              cacheName: '3d-models',
              expiration: { maxEntries: 50 }
            }
          }
        ]
      }
    },

    capacitor: {
      hideSplashscreen: true
    }
  };
});

5.2 Sprint 1.2 - Device Detection System (Week 1-2)
Code: Device Tier Detection
// src/composables/useDeviceTier.ts
import { ref, computed } from 'vue';

export type DeviceTier = 'high' | 'medium' | 'low';

export interface DeviceCapabilities {
  tier: DeviceTier;
  memory: number;
  cores: number;
  gpuRenderer: string;
  maxTextureSize: number;
  supportsWebGL2: boolean;
  pixelRatio: number;
  isMobile: boolean;
}

export function useDeviceTier() {
  const capabilities = ref<DeviceCapabilities | null>(null);

  function detectCapabilities(): DeviceCapabilities {
    // WebGL capabilities
    const canvas = document.createElement('canvas');
    const gl = canvas.getContext('webgl2') ||
               canvas.getContext('webgl');

    let gpuRenderer = 'unknown';
    let maxTextureSize = 2048;
    let supportsWebGL2 = false;

    if (gl) {
      supportsWebGL2 = !!(canvas.getContext('webgl2'));
      maxTextureSize = gl.getParameter(gl.MAX_TEXTURE_SIZE);

      const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');
      if (debugInfo) {
        gpuRenderer = gl.getParameter(
          debugInfo.UNMASKED_RENDERER_WEBGL
        );
      }
    }

    const memory = (navigator as any).deviceMemory || 2;
    const cores = navigator.hardwareConcurrency || 2;
    const isMobile = /Android|iPhone|iPad|iPod/i
      .test(navigator.userAgent);

    // Determine tier
    let tier: DeviceTier = 'medium';

    if (memory >= 6 && cores >= 6 && supportsWebGL2) {
      tier = 'high';
    } else if (memory <= 2 || cores <= 2 || !supportsWebGL2) {
      tier = 'low';
    }

    return {
      tier,
      memory,
      cores,
      gpuRenderer,
      maxTextureSize,
      supportsWebGL2,
      pixelRatio: window.devicePixelRatio,
      isMobile
    };
  }

  function initDeviceDetection() {
    capabilities.value = detectCapabilities();
  }

  const modelQuality = computed(() => {
    if (!capabilities.value) return 'low';
    const qualityMap: Record<DeviceTier, string> = {
      high: 'high',
      medium: 'med',
      low: 'low'
    };
    return qualityMap[capabilities.value.tier];
  });

  const maxPixelRatio = computed(() => {
    if (!capabilities.value) return 1;
    const ratioMap: Record<DeviceTier, number> = {
      high: Math.min(window.devicePixelRatio, 2),
      medium: Math.min(window.devicePixelRatio, 1.5),
      low: 1
    };
    return ratioMap[capabilities.value.tier];
  });

  const shouldUseAntialias = computed(() => {
    return capabilities.value?.tier === 'high';
  });

  return {
    capabilities,
    modelQuality,
    maxPixelRatio,
    shouldUseAntialias,
    initDeviceDetection
  };
}

5.3 Sprint 1.3 - Three.js Core Setup (Week 2)
Code: Scene Manager
// src/services/three/SceneManager.ts
import * as THREE from 'three';
import { OrbitControls } from
  'three/examples/jsm/controls/OrbitControls';
import { CSS2DRenderer } from
  'three/examples/jsm/renderers/CSS2DRenderer';
import type { DeviceCapabilities } from
  '@/composables/useDeviceTier';

export class SceneManager {
  public scene: THREE.Scene;
  public camera: THREE.PerspectiveCamera;
  public renderer: THREE.WebGLRenderer;
  public labelRenderer: CSS2DRenderer;
  public controls: OrbitControls;
  public clock: THREE.Clock;

  private animationId: number | null = null;
  private container: HTMLElement;
  private capabilities: DeviceCapabilities;

  constructor(
    container: HTMLElement,
    capabilities: DeviceCapabilities
  ) {
    this.container = container;
    this.capabilities = capabilities;
    this.clock = new THREE.Clock();

    this.scene = this.createScene();
    this.camera = this.createCamera();
    this.renderer = this.createRenderer();
    this.labelRenderer = this.createLabelRenderer();
    this.controls = this.createControls();

    this.setupLighting();
    this.setupResizeObserver();
  }

  private createScene(): THREE.Scene {
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xf5f5f5);

    // Fog for depth perception - skip on low-end
    if (this.capabilities.tier !== 'low') {
      scene.fog = new THREE.FogExp2(0xf5f5f5, 0.05);
    }

    return scene;
  }

  private createCamera(): THREE.PerspectiveCamera {
    const { width, height } = this.container.getBoundingClientRect();
    const camera = new THREE.PerspectiveCamera(
      45,
      width / height,
      0.01,
      100
    );
    camera.position.set(0, 1, 3);
    return camera;
  }

  private createRenderer(): THREE.WebGLRenderer {
    const renderer = new THREE.WebGLRenderer({
      antialias: this.capabilities.tier === 'high',
      powerPreference: this.capabilities.tier === 'high'
        ? 'high-performance'
        : 'default',
      precision: this.capabilities.tier === 'low'
        ? 'mediump'
        : 'highp',
      logarithmicDepthBuffer: false
    });

    renderer.setPixelRatio(this.getOptimalPixelRatio());
    renderer.setSize(
      this.container.clientWidth,
      this.container.clientHeight
    );

    // Shadow maps only on high/medium
    if (this.capabilities.tier !== 'low') {
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    }

    // Color management
    renderer.outputColorSpace = THREE.SRGBColorSpace;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.0;

    this.container.appendChild(renderer.domElement);
    return renderer;
  }

  private createLabelRenderer(): CSS2DRenderer {
    const labelRenderer = new CSS2DRenderer();
    labelRenderer.setSize(
      this.container.clientWidth,
      this.container.clientHeight
    );
    labelRenderer.domElement.style.position = 'absolute';
    labelRenderer.domElement.style.top = '0';
    labelRenderer.domElement.style.pointerEvents = 'none';
    this.container.appendChild(labelRenderer.domElement);
    return labelRenderer;
  }

  private createControls(): OrbitControls {
    const controls = new OrbitControls(
      this.camera,
      this.renderer.domElement
    );
    controls.enableDamping = true;
    controls.dampingFactor = 0.05;
    controls.minDistance = 0.5;
    controls.maxDistance = 10;
    controls.maxPolarAngle = Math.PI;
    controls.enablePan = true;
    controls.panSpeed = 0.8;
    controls.rotateSpeed = 0.8;

    // Touch controls
    controls.touches = {
      ONE: THREE.TOUCH.ROTATE,
      TWO: THREE.TOUCH.DOLLY_PAN
    };

    return controls;
  }

  private setupLighting(): void {
    // Ambient light - always
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
    this.scene.add(ambientLight);

    // Directional light
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
    dirLight.position.set(5, 10, 7);

    if (this.capabilities.tier !== 'low') {
      dirLight.castShadow = true;
      dirLight.shadow.mapSize.width = 1024;
      dirLight.shadow.mapSize.height = 1024;
    }

    this.scene.add(dirLight);

    // Fill light - only high/medium
    if (this.capabilities.tier !== 'low') {
      const fillLight = new THREE.DirectionalLight(0x8080ff, 0.3);
      fillLight.position.set(-5, 0, -5);
      this.scene.add(fillLight);
    }
  }

  private getOptimalPixelRatio(): number {
    const ratioMap: Record<string, number> = {
      high: Math.min(window.devicePixelRatio, 2),
      medium: Math.min(window.devicePixelRatio, 1.5),
      low: 1
    };
    return ratioMap[this.capabilities.tier] || 1;
  }

  private setupResizeObserver(): void {
    const observer = new ResizeObserver(() => {
      this.handleResize();
    });
    observer.observe(this.container);
  }

  handleResize(): void {
    const width = this.container.clientWidth;
    const height = this.container.clientHeight;

    this.camera.aspect = width / height;
    this.camera.updateProjectionMatrix();

    this.renderer.setSize(width, height);
    this.labelRenderer.setSize(width, height);
  }

  start(onFrame?: (delta: number) => void): void {
    const animate = () => {
      this.animationId = requestAnimationFrame(animate);
      const delta = this.clock.getDelta();

      this.controls.update();

      if (onFrame) onFrame(delta);

      this.renderer.render(this.scene, this.camera);
      this.labelRenderer.render(this.scene, this.camera);
    };
    animate();
  }

  stop(): void {
    if (this.animationId) {
      cancelAnimationFrame(this.animationId);
      this.animationId = null;
    }
  }

  dispose(): void {
    this.stop();
    this.renderer.dispose();
    this.controls.dispose();
    this.container.removeChild(this.renderer.domElement);
    this.container.removeChild(this.labelRenderer.domElement);
  }
}

5.4 Sprint 1.4 - Model Loading System (Week 2-3)
Code: Model Manager with LOD
// src/services/three/ModelManager.ts
import * as THREE from 'three';
import { GLTFLoader } from
  'three/examples/jsm/loaders/GLTFLoader';
import { DRACOLoader } from
  'three/examples/jsm/loaders/DRACOLoader';
import type { DeviceTier } from '@/composables/useDeviceTier';

interface ModelVariants {
  high: string;
  med: string;
  low: string;
}

interface LoadOptions {
  tier: DeviceTier;
  onProgress?: (progress: number) => void;
  useLOD?: boolean;
}

export class ModelManager {
  private loader: GLTFLoader;
  private dracoLoader: DRACOLoader;
  private loadedModels: Map<string, THREE.Object3D>;

  constructor() {
    this.loadedModels = new Map();

    // Setup DRACO decoder
    this.dracoLoader = new DRACOLoader();
    this.dracoLoader.setDecoderPath(
      'https://www.gstatic.com/draco/versioned/decoders/1.5.6/'
    );
    this.dracoLoader.preload();

    // Setup GLTF loader
    this.loader = new GLTFLoader();
    this.loader.setDRACOLoader(this.dracoLoader);
  }

  async loadSpeciesModel(
    speciesId: string,
    variants: ModelVariants,
    options: LoadOptions
  ): Promise<THREE.Object3D> {
    const cacheKey = `${speciesId}_${options.tier}`;

    if (this.loadedModels.has(cacheKey)) {
      return this.loadedModels.get(cacheKey)!.clone();
    }

    const modelPath = variants[options.tier];

    const gltf = await this.loadGLTF(
      modelPath,
      options.onProgress
    );

    const model = gltf.scene;

    // Apply optimizations
    this.optimizeModel(model, options.tier);

    // Setup LOD if requested
    if (options.useLOD && options.tier === 'high') {
      return this.setupLOD(speciesId, variants, options);
    }

    // Cache model
    this.loadedModels.set(cacheKey, model);

    return model;
  }

  private loadGLTF(
    path: string,
    onProgress?: (progress: number) => void
  ): Promise<any> {
    return new Promise((resolve, reject) => {
      this.loader.load(
        path,
        resolve,
        (event) => {
          if (onProgress && event.total > 0) {
            onProgress((event.loaded / event.total) * 100);
          }
        },
        reject
      );
    });
  }

  private optimizeModel(
    model: THREE.Object3D,
    tier: DeviceTier
  ): void {
    model.traverse((child) => {
      if (child instanceof THREE.Mesh) {
        // Enable frustum culling
        child.frustumCulled = true;

        // Cast/receive shadows
        child.castShadow = tier !== 'low';
        child.receiveShadow = tier !== 'low';

        if (child.material) {
          const material = child.material as THREE.Material;

          // Low-end: use basic material
          if (tier === 'low' && 
              child.material instanceof THREE.MeshStandardMaterial) {
            const basicMat = new THREE.MeshLambertMaterial({
              color: (child.material as THREE.MeshStandardMaterial)
                .color,
              map: (child.material as THREE.MeshStandardMaterial)
                .map
            });
            child.material = basicMat;
          }

          // Texture optimization
          if (
            child.material instanceof THREE.MeshStandardMaterial &&
            child.material.map
          ) {
            child.material.map.anisotropy = tier === 'high' ? 16 : 1;
          }
        }
      }
    });
  }

  private async setupLOD(
    speciesId: string,
    variants: ModelVariants,
    options: LoadOptions
  ): Promise<THREE.LOD> {
    const lod = new THREE.LOD();

    const [highGltf, medGltf, lowGltf] = await Promise.all([
      this.loadGLTF(variants.high),
      this.loadGLTF(variants.med),
      this.loadGLTF(variants.low)
    ]);

    lod.addLevel(highGltf.scene, 0);
    lod.addLevel(medGltf.scene, 3);
    lod.addLevel(lowGltf.scene, 8);

    return lod;
  }

  clearCache(): void {
    this.loadedModels.forEach((model) => {
      model.traverse((child) => {
        if (child instanceof THREE.Mesh) {
          child.geometry.dispose();
          if (Array.isArray(child.material)) {
            child.material.forEach((m) => m.dispose());
          } else {
            child.material.dispose();
          }
        }
      });
    });
    this.loadedModels.clear();
  }
}

5.5 Sprint 1.5 - Annotation System (Week 3)
Code: Annotation Manager
// src/services/three/AnnotationManager.ts
import * as THREE from 'three';
import { CSS2DObject } from
  'three/examples/jsm/renderers/CSS2DRenderer';
import gsap from 'gsap';

export interface AnnotationData {
  id: string;
  label: string;
  description: string;
  position: THREE.Vector3;
  color?: string;
  mediaUrl?: string;
  category?: string;
}

export interface AnnotationPin {
  mesh: THREE.Mesh;
  label: CSS2DObject;
  data: AnnotationData;
  line: THREE.Line;
}

export class AnnotationManager {
  private scene: THREE.Scene;
  private camera: THREE.Camera;
  private renderer: THREE.WebGLRenderer;
  private pins: Map<string, AnnotationPin>;
  private raycaster: THREE.Raycaster;
  private visible: boolean = true;

  private onPinClick?: (annotation: AnnotationData) => void;

  constructor(
    scene: THREE.Scene,
    camera: THREE.Camera,
    renderer: THREE.WebGLRenderer
  ) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.pins = new Map();
    this.raycaster = new THREE.Raycaster();
  }

  addAnnotation(data: AnnotationData): void {
    const pin = this.createPin(data);
    this.pins.set(data.id, pin);
    this.scene.add(pin.mesh);
    this.scene.add(pin.line);

    // Entrance animation
    this.animatePinEntrance(pin.mesh);
  }

  private createPin(data: AnnotationData): AnnotationPin {
    const color = data.color || '#FF4444';

    // Pin sphere
    const geometry = new THREE.SphereGeometry(0.025, 12, 12);
    const material = new THREE.MeshBasicMaterial({
      color: new THREE.Color(color),
      depthTest: false,
      transparent: true
    });
    const mesh = new THREE.Mesh(geometry, material);
    mesh.position.copy(data.position);
    mesh.userData = { annotationId: data.id, type: 'annotation' };
    mesh.renderOrder = 999;

    // Outer ring for visibility
    const ringGeo = new THREE.RingGeometry(0.030, 0.040, 16);
    const ringMat = new THREE.MeshBasicMaterial({
      color: new THREE.Color(color),
      side: THREE.DoubleSide,
      depthTest: false,
      transparent: true,
      opacity: 0.5
    });
    const ring = new THREE.Mesh(ringGeo, ringMat);
    mesh.add(ring);

    // CSS2D Label
    const labelDiv = document.createElement('div');
    labelDiv.className = 'annotation-label';
    labelDiv.innerHTML = `
      <span class="annotation-dot" 
            style="background: ${color}"></span>
      <span class="annotation-text">${data.label}</span>
    `;
    const label = new CSS2DObject(labelDiv);
    label.position.set(0.05, 0.05, 0);
    mesh.add(label);

    // Connection line
    const linePoints = [
      new THREE.Vector3(0, 0, 0),
      new THREE.Vector3(0.04, 0.04, 0)
    ];
    const lineGeometry =
      new THREE.BufferGeometry().setFromPoints(linePoints);
    const lineMaterial = new THREE.LineBasicMaterial({
      color: new THREE.Color(color),
      depthTest: false,
      transparent: true,
      opacity: 0.6
    });
    const line = new THREE.Line(lineGeometry, lineMaterial);
    mesh.add(line);

    // Standalone line from pin to label
    const connectorPoints = [
      data.position,
      new THREE.Vector3(
        data.position.x + 0.1,
        data.position.y + 0.1,
        data.position.z
      )
    ];
    const connectorGeo = 
      new THREE.BufferGeometry().setFromPoints(connectorPoints);
    const connector = new THREE.Line(connectorGeo, lineMaterial);

    return { mesh, label, data, line: connector };
  }

  private animatePinEntrance(mesh: THREE.Mesh): void {
    mesh.scale.setScalar(0);
    gsap.to(mesh.scale, {
      x: 1, y: 1, z: 1,
      duration: 0.4,
      ease: 'back.out(1.7)'
    });

    // Pulse animation loop
    gsap.to(mesh.scale, {
      x: 1.2, y: 1.2, z: 1.2,
      duration: 1,
      yoyo: true,
      repeat: -1,
      ease: 'power1.inOut',
      delay: 0.4
    });
  }

  handleClick(event: MouseEvent | TouchEvent): string | null {
    const coords = this.getEventCoords(event);
    this.raycaster.setFromCamera(coords, this.camera);

    const meshes = Array.from(this.pins.values())
      .map((p) => p.mesh);
    const intersects = this.raycaster.intersectObjects(
      meshes,
      true
    );

    if (intersects.length > 0) {
      let object = intersects[0].object;

      // Traverse up to find annotation mesh
      while (object.parent && !object.userData.annotationId) {
        object = object.parent as THREE.Mesh;
      }

      const annotationId = object.userData.annotationId;
      if (annotationId) {
        const pin = this.pins.get(annotationId);
        if (pin && this.onPinClick) {
          this.onPinClick(pin.data);

          // Click animation
          gsap.to(object.scale, {
            x: 1.5, y: 1.5, z: 1.5,
            duration: 0.1,
            yoyo: true,
            repeat: 1
          });
        }
        return annotationId;
      }
    }

    return null;
  }

  private getEventCoords(
    event: MouseEvent | TouchEvent
  ): THREE.Vector2 {
    const rect = this.renderer.domElement.getBoundingClientRect();
    let clientX: number, clientY: number;

    if (event instanceof TouchEvent) {
      clientX = event.touches[0]?.clientX ||
                event.changedTouches[0]?.clientX || 0;
      clientY = event.touches[0]?.clientY ||
                event.changedTouches[0]?.clientY || 0;
    } else {
      clientX = event.clientX;
      clientY = event.clientY;
    }

    return new THREE.Vector2(
      ((clientX - rect.left) / rect.width) * 2 - 1,
      -((clientY - rect.top) / rect.height) * 2 + 1
    );
  }

  setOnPinClick(callback: (data: AnnotationData) => void): void {
    this.onPinClick = callback;
  }

  toggleVisibility(visible: boolean): void {
    this.visible = visible;
    this.pins.forEach((pin) => {
      pin.mesh.visible = visible;
    });
  }

  focusOnAnnotation(id: string): void {
    const pin = this.pins.get(id);
    if (!pin) return;

    gsap.to(this.camera.position, {
      x: pin.data.position.x + 0.5,
      y: pin.data.position.y + 0.5,
      z: pin.data.position.z + 1,
      duration: 1,
      ease: 'power2.inOut'
    });
  }

  removeAnnotation(id: string): void {
    const pin = this.pins.get(id);
    if (!pin) return;

    this.scene.remove(pin.mesh);
    this.scene.remove(pin.line);
    this.pins.delete(id);
  }

  clearAll(): void {
    this.pins.forEach((_, id) => this.removeAnnotation(id));
  }
}

Code: Species Viewer Vue Component
<!-- src/components/viewer/SpeciesViewer.vue -->
<template>
  <div class="species-viewer" ref="viewerContainer">
    <!-- Three.js Canvas -->
    <canvas ref="canvas" class="viewer-canvas" />

    <!-- Labels overlay (CSS2D) -->
    <div ref="labelContainer" class="label-container" />

    <!-- Loading overlay -->
    <Transition name="fade">
      <div v-if="isLoading" class="viewer-loading">
        <q-circular-progress
          :value="loadProgress"
          size="60px"
          color="primary"
          track-color="grey-3"
        />
        <div class="text-caption q-mt-sm">
          Loading {{ species?.name }}...
        </div>
      </div>
    </Transition>

    <!-- Viewer Controls -->
    <div class="viewer-controls">
      <q-btn
        round
        unelevated
        color="white"
        text-color="primary"
        icon="rotate_right"
        @click="toggleAutoRotate"
        :class="{ 'active-btn': autoRotating }"
      />
      <q-btn
        round
        unelevated
        color="white"
        text-color="primary"
        icon="label"
        @click="toggleAnnotations"
        :class="{ 'active-btn': showAnnotations }"
      />
      <q-btn
        round
        unelevated
        color="white"
        text-color="primary"
        icon="center_focus_strong"
        @click="resetCamera"
      />
      <q-btn
        v-if="arSupported"
        round
        unelevated
        color="primary"
        icon="view_in_ar"
        @click="launchAR"
      />
    </div>

    <!-- Annotation Detail Sheet -->
    <q-dialog
      v-model="showAnnotationDetail"
      position="bottom"
    >
      <q-card class="annotation-detail-card">
        <q-card-section class="row items-center">
          <div class="text-h6">{{ selectedAnnotation?.label }}</div>
          <q-space />
          <q-btn icon="close" flat round dense
                 v-close-popup />
        </q-card-section>

        <q-separator />

        <q-card-section>
          <p class="text-body2">
            {{ selectedAnnotation?.description }}
          </p>
          <q-img
            v-if="selectedAnnotation?.mediaUrl"
            :src="selectedAnnotation.mediaUrl"
            class="q-mt-sm rounded-borders"
          />
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- Parts List -->
    <q-drawer
      v-model="showPartsList"
      side="right"
      :width="280"
      class="parts-drawer"
    >
      <q-list padding>
        <q-item-label header>Body Parts</q-item-label>
        <q-item
          v-for="annotation in annotations"
          :key="annotation.id"
          clickable
          v-ripple
          @click="focusPart(annotation.id)"
        >
          <q-item-section avatar>
            <q-icon
              name="place"
              :color="annotation.color || 'red'"
            />
          </q-item-section>
          <q-item-section>
            <q-item-label>{{ annotation.label }}</q-item-label>
            <q-item-label caption lines="2">
              {{ annotation.description }}
            </q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </q-drawer>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue';
import { SceneManager } from '@/services/three/SceneManager';
import { ModelManager } from '@/services/three/ModelManager';
import { AnnotationManager } from
  '@/services/three/AnnotationManager';
import { useDeviceTier } from '@/composables/useDeviceTier';
import { useQuasar } from 'quasar';
import type { Species } from '@/types/species.types';
import type { AnnotationData } from
  '@/services/three/AnnotationManager';

interface Props {
  species: Species | null;
  annotations: AnnotationData[];
}

const props = defineProps<Props>();
const emit = defineEmits(['ar-launch', 'annotation-click']);

const $q = useQuasar();

// Refs
const viewerContainer = ref<HTMLElement | null>(null);
const canvas = ref<HTMLCanvasElement | null>(null);
const labelContainer = ref<HTMLElement | null>(null);

// State
const isLoading = ref(false);
const loadProgress = ref(0);
const autoRotating = ref(false);
const showAnnotations = ref(true);
const showAnnotationDetail = ref(false);
const showPartsList = ref(false);
const selectedAnnotation = ref<AnnotationData | null>(null);
const arSupported = ref(false);

// Three.js managers
let sceneManager: SceneManager | null = null;
let modelManager: ModelManager | null = null;
let annotationManager: AnnotationManager | null = null;

const { capabilities, initDeviceDetection } = useDeviceTier();

onMounted(async () => {
  initDeviceDetection();

  if (!viewerContainer.value || !capabilities.value) return;

  // Init Three.js
  sceneManager = new SceneManager(
    viewerContainer.value,
    capabilities.value
  );
  modelManager = new ModelManager();
  annotationManager = new AnnotationManager(
    sceneManager.scene,
    sceneManager.camera,
    sceneManager.renderer
  );

  // Setup annotation click handler
  annotationManager.setOnPinClick((data) => {
    selectedAnnotation.value = data;
    showAnnotationDetail.value = true;
    emit('annotation-click', data);
  });

  // Setup touch/click events
  viewerContainer.value.addEventListener(
    'click',
    handleInteraction
  );
  viewerContainer.value.addEventListener(
    'touchend',
    handleInteraction
  );

  // Load species model
  if (props.species) {
    await loadSpecies(props.species);
  }

  // Check AR support
  arSupported.value = await checkARSupport();

  // Start render loop
  sceneManager.start((delta) => {
    if (autoRotating.value && sceneManager) {
      sceneManager.scene.rotation.y += delta * 0.5;
    }
  });
});

onUnmounted(() => {
  sceneManager?.dispose();
  modelManager?.clearCache();
  viewerContainer.value?.removeEventListener(
    'click',
    handleInteraction
  );
});

async function loadSpecies(species: Species): Promise<void> {
  if (!sceneManager || !modelManager || !capabilities.value) return;

  isLoading.value = true;
  loadProgress.value = 0;

  try {
    // Clear previous model
    const existing = sceneManager.scene.getObjectByName('species');
    if (existing) sceneManager.scene.remove(existing);

    const model = await modelManager.loadSpeciesModel(
      species.id,
      species.modelVariants,
      {
        tier: capabilities.value.tier,
        onProgress: (p) => { loadProgress.value = p; },
        useLOD: capabilities.value.tier === 'high'
      }
    );

    model.name = 'species';

    // Center model
    const box = new THREE.Box3().setFromObject(model);
    const center = box.getCenter(new THREE.Vector3());
    model.position.sub(center);

    sceneManager.scene.add(model);

  } catch (error) {
    $q.notify({
      type: 'negative',
      message: 'Failed to load species model'
    });
    console.error(error);
  } finally {
    isLoading.value = false;
  }
}

function handleInteraction(event: MouseEvent | TouchEvent): void {
  annotationManager?.handleClick(event);
}

function toggleAutoRotate(): void {
  autoRotating.value = !autoRotating.value;
}

function toggleAnnotations(): void {
  showAnnotations.value = !showAnnotations.value;
  annotationManager?.toggleVisibility(showAnnotations.value);
}

function resetCamera(): void {
  if (!sceneManager) return;
  sceneManager.camera.position.set(0, 1, 3);
  sceneManager.controls.reset();
}

function focusPart(annotationId: string): void {
  annotationManager?.focusOnAnnotation(annotationId);
  showPartsList.value = false;
}

function launchAR(): void {
  emit('ar-launch');
}

async function checkARSupport(): Promise<boolean> {
  if (!navigator.xr) return false;
  return await navigator.xr
    .isSessionSupported('immersive-ar')
    .catch(() => false);
}

// Watch for species changes
watch(() => props.species, (newSpecies) => {
  if (newSpecies) loadSpecies(newSpecies);
});

// Watch for annotation changes
watch(() => props.annotations, (newAnnotations) => {
  annotationManager?.clearAll();
  newAnnotations.forEach((ann) => {
    annotationManager?.addAnnotation(ann);
  });
}, { deep: true });
</script>

<style scoped lang="scss">
.species-viewer {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #f5f5f5;
  border-radius: 12px;
}

.viewer-canvas {
  width: 100%;
  height: 100%;
}

.label-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.viewer-loading {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(245, 245, 245, 0.9);
  z-index: 10;
}

.viewer-controls {
  position: absolute;
  bottom: 16px;
  right: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  z-index: 5;
}

.active-btn {
  box-shadow: 0 0 0 2px var(--q-primary);
}

.annotation-detail-card {
  width: 100%;
  max-width: 500px;
  border-radius: 16px 16px 0 0;
}

:deep(.annotation-label) {
  display: flex;
  align-items: center;
  gap: 4px;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 11px;
  font-weight: 600;
  white-space: nowrap;
  pointer-events: auto;
  cursor: pointer;

  &:hover {
    background: rgba(0, 0, 0, 0.9);
  }
}

:deep(.annotation-dot) {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>

6. Phase 2: Offline & Sync
6.1 Sprint 2.1 - Database Setup (Week 4)
Code: Dexie Database Setup

// src/services/db/database.ts
import Dexie, { type Table } from 'dexie';

export interface DBSpecies {
  id: string;
  name: string;
  scientificName: string;
  category: string;
  description: string;
  modelVariants: {
    high: string;
    med: string;
    low: string;
  };
  thumbnailUrl: string;
  isDownloaded: boolean;
  downloadedAt?: Date;
  lastModified: Date;
  syncStatus: 'synced' | 'pending' | 'error';
}

export interface DBAnnotation {
  id: string;
  speciesId: string;
  label: string;
  description: string;
  positionX: number;
  positionY: number;
  positionZ: number;
  color: string;
  mediaUrl?: string;
  category?: string;
  createdAt: Date;
  updatedAt: Date;
  syncStatus: 'synced' | 'pending' | 'deleted';
}

export interface DBModelCache {
  id: string;
  speciesId: string;
  quality: 'high' | 'med' | 'low';
  filePath: string;
  fileSize: number;
  cachedAt: Date;
}

export interface DBSyncQueue {
  id?: number;
  entityType: 'species' | 'annotation' | 'progress';
  entityId: string;
  operation: 'create' | 'update' | 'delete';
  payload: string; // JSON
  createdAt: Date;
  attempts: number;
  lastError?: string;
}

export class SpeciesDatabase extends Dexie {
  species!: Table<DBSpecies>;
  annotations!: Table<DBAnnotation>;
  modelCache!: Table<DBModelCache>;
  syncQueue!: Table<DBSyncQueue>;

  constructor() {
    super('SpeciesARDatabase');

    this.version(1).stores({
      species: 'id, name, category, isDownloaded, syncStatus',
      annotations: 'id, speciesId, syncStatus, createdAt',
      modelCache: 'id, speciesId, quality, cachedAt',
      syncQueue: '++id, entityType, entityId, operation, createdAt'
    });
  }
}

export const db = new SpeciesDatabase();

6.2 Sprint 2.2 - Sync Engine (Week 4-5)
Code: Sync Manager
// src/services/syncManager.ts
import { Network } from '@capacitor/network';
import { db } from './db/database';
import { speciesApi } from './api/speciesApi';
import { annotationApi } from './api/annotationApi';
import { useSyncStore } from '@/stores/syncStore';

export class SyncManager {
  private isRunning = false;
  private syncInterval: ReturnType<typeof setInterval> | null = null;

  async initialize(): Promise<void> {
    // Listen for network changes
    Network.addListener('networkStatusChange', async (status) => {
      if (status.connected) {
        await this.runSync();
      }
    });

    // Run sync on init if online
    const status = await Network.getStatus();
    if (status.connected) {
      await this.runSync();
    }

    // Periodic sync every 5 minutes
    this.syncInterval = setInterval(async () => {
      const currentStatus = await Network.getStatus();
      if (currentStatus.connected) {
        await this.runSync();
      }
    }, 5 * 60 * 1000);
  }

  async runSync(): Promise<void> {
    if (this.isRunning) return;

    const syncStore = useSyncStore();
    this.isRunning = true;
    syncStore.setSyncing(true);

    try {
      // 1. Pull remote changes
      await this.pullRemoteChanges();

      // 2. Push local changes
      await this.pushLocalChanges();

      syncStore.setLastSynced(new Date());
      syncStore.setSyncError(null);
    } catch (error) {
      const message = error instanceof Error
        ? error.message
        : 'Sync failed';
      syncStore.setSyncError(message);
    } finally {
      this.isRunning = false;
      syncStore.setSyncing(false);
    }
  }

  private async pullRemoteChanges(): Promise<void> {
    const syncStore = useSyncStore();
    const lastSync = syncStore.lastSynced;

    // Fetch updated species
    const remoteSpecies = await speciesApi
      .getUpdatedSince(lastSync);

    // Upsert to local DB
    await db.transaction('rw', db.species, async () => {
      for (const species of remoteSpecies) {
        await db.species.put({
          ...species,
          syncStatus: 'synced'
        });
      }
    });

    // Fetch updated annotations
    const remoteAnnotations = await annotationApi
      .getUpdatedSince(lastSync);

    await db.transaction('rw', db.annotations, async () => {
      for (const annotation of remoteAnnotations) {
        await db.annotations.put({
          ...annotation,
          syncStatus: 'synced'
        });
      }
    });
  }

  private async pushLocalChanges(): Promise<void> {
    const queueItems = await db.syncQueue
      .orderBy('createdAt')
      .toArray();

    for (const item of queueItems) {
      try {
        const payload = JSON.parse(item.payload);

        switch (item.entityType) {
          case 'annotation':
            await this.syncAnnotation(item.operation, payload);
            break;
          case 'species':
            await this.syncSpecies(item.operation, payload);
            break;
        }

        // Remove from queue on success
        if (item.id) await db.syncQueue.delete(item.id);

      } catch (error) {
        // Increment attempt counter
        if (item.id) {
          await db.syncQueue.update(item.id, {
            attempts: item.attempts + 1,
            lastError: error instanceof Error
              ? error.message
              : 'Unknown error'
          });
        }
      }
    }
  }

  private async syncAnnotation(
    operation: string,
    payload: any
  ): Promise<void> {
    switch (operation) {
      case 'create':
        await annotationApi.create(payload);
        break;
      case 'update':
        await annotationApi.update(payload.id, payload);
        break;
      case 'delete':
        await annotationApi.delete(payload.id);
        break;
    }
  }

  private async syncSpecies(
    operation: string,
    payload: any
  ): Promise<void> {
    // Handle species sync operations
    if (operation === 'update') {
      await speciesApi.update(payload.id, payload);
    }
  }

  async queueOperation(
    entityType: 'species' | 'annotation' | 'progress',
    entityId: string,
    operation: 'create' | 'update' | 'delete',
    payload: object
  ): Promise<void> {
    await db.syncQueue.add({
      entityType,
      entityId,
      operation,
      payload: JSON.stringify(payload),
      createdAt: new Date(),
      attempts: 0
    });
  }

  destroy(): void {
    if (this.syncInterval) {
      clearInterval(this.syncInterval);
    }
  }
}

export const syncManager = new SyncManager();


6.3 Sprint 2.3 - Model Download Manager (Week 5)
Code: Model Cache Composable
// src/composables/useModelCache.ts
import { ref } from 'vue';
import { Filesystem, Directory } from '@capacitor/filesystem';
import { Network } from '@capacitor/network';
import { db } from '@/services/db/database';

export interface DownloadProgress {
  speciesId: string;
  quality: 'high' | 'med' | 'low';
  progress: number;
  status: 'pending' | 'downloading' | 'done' | 'error';
}

export function useModelCache() {
  const downloads = ref<Map<string, DownloadProgress>>(new Map());

  async function isModelCached(
    speciesId: string,
    quality: 'high' | 'med' | 'low'
  ): Promise<boolean> {
    const cached = await db.modelCache
      .where({ speciesId, quality })
      .first();

    if (!cached) return false;

    try {
      await Filesystem.stat({
        path: cached.filePath,
        directory: Directory.Data
      });
      return true;
    } catch {
      // File no longer exists, clean up record
      await db.modelCache.delete(cached.id);
      return false;
    }
  }

  async function getCachedModelPath(
    speciesId: string,
    quality: 'high' | 'med' | 'low'
  ): Promise<string | null> {
    const cached = await db.modelCache
      .where({ speciesId, quality })
      .first();

    if (!cached) return null;

    const fileResult = await Filesystem.getUri({
      path: cached.filePath,
      directory: Directory.Data
    });

    return fileResult.uri;
  }

  async function downloadModel(
    speciesId: string,
    modelUrl: string,
    quality: 'high' | 'med' | 'low'
  ): Promise<string> {
    const progressKey = `${speciesId}_${quality}`;

    downloads.value.set(progressKey, {
      speciesId,
      quality,
      progress: 0,
      status: 'downloading'
    });

    try {
      const networkStatus = await Network.getStatus();
      if (!networkStatus.connected) {
        throw new Error('No internet connection');
      }

      // Fetch model file
      const response = await fetch(modelUrl);
      if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
      }

      const contentLength = parseInt(
        response.headers.get('content-length') || '0'
      );
      const reader = response.body?.getReader();

      if (!reader) throw new Error('Cannot read response');

      const chunks: Uint8Array[] = [];
      let received = 0;

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        chunks.push(value);
        received += value.length;

        if (contentLength > 0) {
          downloads.value.set(progressKey, {
            speciesId,
            quality,
            progress: Math.round((received / contentLength) * 100),
            status: 'downloading'
          });
        }
      }

      // Combine chunks
      const blob = new Blob(chunks);
      const base64 = await blobToBase64(blob);

      // Save to filesystem
      const filePath = `models/${speciesId}_${quality}.glb`;
      await Filesystem.writeFile({
        path: filePath,
        data: base64,
        directory: Directory.Data,
        recursive: true
      });

      // Save cache record
      await db.modelCache.put({
        id: `${speciesId}_${quality}`,
        speciesId,
        quality,
        filePath,
        fileSize: blob.size,
        cachedAt: new Date()
      });

      // Update species record
      await db.species.update(speciesId, {
        isDownloaded: true,
        downloadedAt: new Date()
      });

      downloads.value.set(progressKey, {
        speciesId,
        quality,
        progress: 100,
        status: 'done'
      });

      const uri = await Filesystem.getUri({
        path: filePath,
        directory: Directory.Data
      });

      return uri.uri;

    } catch (error) {
      downloads.value.set(progressKey, {
        speciesId,
        quality,
        progress: 0,
        status: 'error'
      });
      throw error;
    }
  }

  async function deleteModel(
    speciesId: string,
    quality: 'high' | 'med' | 'low'
  ): Promise<void> {
    const cached = await db.modelCache
      .where({ speciesId, quality })
      .first();

    if (cached) {
      await Filesystem.deleteFile({
        path: cached.filePath,
        directory: Directory.Data
      });
      await db.modelCache.delete(cached.id);
    }
  }

  async function getCacheSize(): Promise<number> {
    const all = await db.modelCache.toArray();
    return all.reduce((sum, item) => sum + item.fileSize, 0);
  }

  function blobToBase64(blob: Blob): Promise<string> {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = () => {
        const result = reader.result as string;
        // Strip data URL prefix
        resolve(result.split(',')[1] || result);
      };
      reader.onerror = reject;
      reader.readAsDataURL(blob);
    });
  }

  return {
    downloads,
    isModelCached,
    getCachedModelPath,
    downloadModel,
    deleteModel,
    getCacheSize
  };
}

7. Phase 3: AR Features
7.1 Sprint 3.1 - 8th Wall Setup (Week 6)
Code: AR Manager
// src/services/ar/ARManager.ts
declare const XR8: any;
declare const XRExtras: any;

export interface ARConfig {
  enableSurface: boolean;
  enableImageTracking: boolean;
  imageTargets?: string[];
}

export class ARManager {
  private initialized = false;
  private xrScene: any = null;

  async initialize(
    canvas: HTMLCanvasElement,
    config: ARConfig
  ): Promise<void> {
    if (this.initialized) return;

    // Load 8th Wall script dynamically
    await this.load8thWallScript();

    await new Promise<void>((resolve) => {
      window.addEventListener('xrloaded', () => {
        resolve();
      });

      const modules = [
        XR8.GlTextureRenderer.pipelineModule(),
        XR8.Threejs.pipelineModule(),
        XR8.XrController.pipelineModule({
          enableWorldPoints: config.enableSurface,
          enableLighting: true,
          scale: 'responsive'
        }),
        XRExtras.AlmostThere.pipelineModule(),
        XRExtras.RuntimeError.pipelineModule(),
      ];

      if (config.enableImageTracking && config.imageTargets) {
        modules.push(
          XRExtras.ImageTargets.pipelineModule()
        );
      }

      XR8.addCameraPipelineModules(modules);

      XR8.run({
        canvas,
        allowedDevices: XR8.XrConfig.device().ANY
      });
    });

    this.xrScene = XR8.Threejs.xrScene();
    this.initialized = true;
  }

  getXRScene(): {
    scene: THREE.Scene;
    camera: THREE.Camera;
    renderer: THREE.WebGLRenderer;
  } {
    return this.xrScene;
  }

  private load8thWallScript(): Promise<void> {
    return new Promise((resolve, reject) => {
      if (document.getElementById('8thwall-script')) {
        resolve();
        return;
      }

      const script = document.createElement('script');
      script.id = '8thwall-script';
      // Replace with your 8th Wall app key
      script.src =
        'https://apps.8thwall.com/xrweb?appKey=YOUR_APP_KEY';
      script.onload = () => resolve();
      script.onerror = reject;
      document.head.appendChild(script);
    });
  }

  stop(): void {
    if (this.initialized) {
      XR8.stop();
      this.initialized = false;
    }
  }
}

7.2 Sprint 3.2 - Surface AR Mode (Week 6-7)
Code: Surface Tracker
// src/services/ar/SurfaceTracker.ts
import * as THREE from 'three';
import { GLTFLoader } from
  'three/examples/jsm/loaders/GLTFLoader';

declare const XR8: any;

export class SurfaceTracker {
  private scene: THREE.Scene;
  private placedModel: THREE.Object3D | null = null;
  private surfaceCursor: THREE.Mesh | null = null;
  private isPlaced = false;

  private onModelPlaced?: () => void;

  constructor(scene: THREE.Scene) {
    this.scene = scene;
    this.createSurfaceCursor();
  }

  private createSurfaceCursor(): void {
    // Surface placement indicator ring
    const geometry = new THREE.RingGeometry(0.1, 0.15, 32);
    const material = new THREE.MeshBasicMaterial({
      color: 0x00ff88,
      side: THREE.DoubleSide,
      transparent: true,
      opacity: 0.7
    });

    this.surfaceCursor = new THREE.Mesh(geometry, material);
    this.surfaceCursor.rotation.x = -Math.PI / 2;
    this.surfaceCursor.visible = false;
    this.scene.add(this.surfaceCursor);
  }

  setupPipelineModule(
    modelPath: string,
    annotations: any[]
  ): any {
    const self = this;

    return {
      name: 'surface-tracker',

      onUpdate({ processCpuResult }: any) {
        const { reality } = processCpuResult;
        if (!reality) return;

        // Update hit test result for cursor
        if (reality.hit) {
          const { position, rotation } = reality.hit;

          if (self.surfaceCursor) {
            self.surfaceCursor.visible = !self.isPlaced;
            self.surfaceCursor.position.set(
              position.x,
              position.y,
              position.z
            );
          }
        }
      },

      // Tap to place model
      async onTapPlace(e: any) {
        if (self.isPlaced) return;

        const { point } = e;
        if (!point) return;

        const loader = new GLTFLoader();
        const gltf = await new Promise<any>((res, rej) => {
          loader.load(modelPath, res, undefined, rej);
        });

        self.placedModel = gltf.scene;

        // Scale and position
        self.placedModel.position.set(
          point.x,
          point.y,
          point.z
        );
        self.placedModel.scale.setScalar(0.3);

        self.scene.add(self.placedModel);

        // Add annotations
        annotations.forEach((ann) => {
          self.addARAnnotation(ann, self.placedModel!);
        });

        // Hide cursor
        if (self.surfaceCursor) {
          self.surfaceCursor.visible = false;
        }

        self.isPlaced = true;

        if (self.onModelPlaced) self.onModelPlaced();
      }
    };
  }

  private addARAnnotation(
    annotation: any,
    model: THREE.Object3D
  ): void {
    const pinGeo = new THREE.SphereGeometry(0.01, 8, 8);
    const pinMat = new THREE.MeshBasicMaterial({
      color: new THREE.Color(annotation.color || '#FF4444'),
      depthTest: false
    });
    const pin = new THREE.Mesh(pinGeo, pinMat);

    // Position relative to model
    pin.position.set(
      annotation.positionX * 0.3,
      annotation.positionY * 0.3,
      annotation.positionZ * 0.3
    );

    pin.userData = { annotation };
    model.add(pin);
  }

  setOnModelPlaced(callback: () => void): void {
    this.onModelPlaced = callback;
  }

  resetPlacement(): void {
    if (this.placedModel) {
      this.scene.remove(this.placedModel);
      this.placedModel = null;
    }
    this.isPlaced = false;
    if (this.surfaceCursor) {
      this.surfaceCursor.visible = true;
    }
  }

  dispose(): void {
    this.resetPlacement();
    if (this.surfaceCursor) {
      this.scene.remove(this.surfaceCursor);
    }
  }
}

7.3 Sprint 3.3 - Image Tracking AR Mode (Week 7)
Code: Image Tracker
// src/services/ar/ImageTracker.ts
import * as THREE from 'three';
import { GLTFLoader } from
  'three/examples/jsm/loaders/GLTFLoader';

declare const XR8: any;

export interface ImageTargetConfig {
  name: string;          // e.g., 'frog-card'
  speciesId: string;
  modelPath: string;
  scale?: number;
}

export class ImageTracker {
  private scene: THREE.Scene;
  private trackedModels: Map<string, THREE.Object3D>;
  private configs: Map<string, ImageTargetConfig>;
  private loader: GLTFLoader;

  constructor(scene: THREE.Scene) {
    this.scene = scene;
    this.trackedModels = new Map();
    this.configs = new Map();
    this.loader = new GLTFLoader();
  }

  registerTargets(targets: ImageTargetConfig[]): void {
    targets.forEach((target) => {
      this.configs.set(target.name, target);
    });
  }

  setupPipelineModule(): any {
    const self = this;

    return {
      name: 'image-tracker',

      // Image found - show model
      async onImageFound(e: any) {
        const { name, position, rotation, scale } = e.detail;
        const config = self.configs.get(name);
        if (!config) return;

        const gltf = await self.loadModel(config.modelPath);
        const model = gltf.scene;

        model.position.copy(position);
        model.quaternion.copy(rotation);
        model.scale.setScalar(config.scale || scale * 0.8);

        self.scene.add(model);
        self.trackedModels.set(name, model);

        // Entrance animation
        self.animateModelIn(model);
      },

      // Image position updated - move model
      onImageUpdated(e: any) {
        const { name, position, rotation } = e.detail;
        const model = self.trackedModels.get(name);
        if (!model) return;

        model.position.copy(position);
        model.quaternion.copy(rotation);
      },

      // Image lost - hide model
      onImageLost(e: any) {
        const { name } = e.detail;
        const model = self.trackedModels.get(name);
        if (!model) return;

        self.scene.remove(model);
        self.trackedModels.delete(name);
      }
    };
  }

  private loadModel(path: string): Promise<any> {
    return new Promise((resolve, reject) => {
      this.loader.load(path, resolve, undefined, reject);
    });
  }

  private animateModelIn(model: THREE.Object3D): void {
    const startScale = model.scale.clone();
    model.scale.setScalar(0);

    let progress = 0;
    const animate = () => {
      progress += 0.05;
      const eased = 1 - Math.pow(1 - progress, 3);
      model.scale.copy(startScale).multiplyScalar(eased);
      if (progress < 1) requestAnimationFrame(animate);
    };

    animate();
  }

  dispose(): void {
    this.trackedModels.forEach((model) => {
      this.scene.remove(model);
    });
    this.trackedModels.clear();
  }
}

Code: AR Viewer Vue Component
<!-- src/components/ar/ARViewer.vue -->
<template>
  <div class="ar-viewer">
    <canvas ref="arCanvas" class="ar-canvas" />

    <!-- AR Mode Toggle -->
    <div class="ar-mode-toggle">
      <q-btn-toggle
        v-model="arMode"
        :options="[
          { label: 'Surface', value: 'surface', icon: 'crop_free' },
          { label: 'Image', value: 'image', icon: 'image_search' }
        ]"
        color="white"
        text-color="primary"
        toggle-color="primary"
        unelevated
        rounded
      />
    </div>

    <!-- Surface Mode Instructions -->
    <Transition name="slide-up">
      <div
        v-if="arMode === 'surface' && !modelPlaced"
        class="ar-instruction"
      >
        <q-icon name="tap_and_play" size="32px" />
        <span>Point at a flat surface and tap to place</span>
      </div>
    </Transition>

    <!-- Image Mode Instructions -->
    <Transition name="slide-up">
      <div
        v-if="arMode === 'image' && !imageDetected"
        class="ar-instruction"
      >
        <q-icon name="image_search" size="32px" />
        <span>Point at a species card to reveal</span>
      </div>
    </Transition>

    <!-- AR Controls -->
    <div class="ar-controls">
      <q-btn
        v-if="modelPlaced"
        round
        color="white"
        text-color="primary"
        icon="refresh"
        @click="resetAR"
        label="Reset"
      />
      <q-btn
        round
        color="negative"
        icon="close"
        @click="exitAR"
      />
    </div>

    <!-- AR Not Supported -->
    <div v-if="!arSupported" class="ar-not-supported">
      <q-icon name="camera_alt" size="48px" color="grey" />
      <h6>AR Not Supported</h6>
      <p>
        Your device or browser doesn't support AR.
        Try using Chrome on Android or Safari on iOS.
      </p>
      <q-btn
        color="primary"
        label="View in 3D Instead"
        @click="exitAR"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue';
import { ARManager } from '@/services/ar/ARManager';
import { SurfaceTracker } from '@/services/ar/SurfaceTracker';
import { ImageTracker } from '@/services/ar/ImageTracker';
import type { Species } from '@/types/species.types';

interface Props {
  species: Species | null;
}

const props = defineProps<Props>();
const emit = defineEmits(['exit']);

const arCanvas = ref<HTMLCanvasElement | null>(null);
const arMode = ref<'surface' | 'image'>('surface');
const modelPlaced = ref(false);
const imageDetected = ref(false);
const arSupported = ref(true);

let arManager: ARManager | null = null;
let surfaceTracker: SurfaceTracker | null = null;
let imageTracker: ImageTracker | null = null;

onMounted(async () => {
  if (!arCanvas.value) return;

  try {
    arManager = new ARManager();

    await arManager.initialize(arCanvas.value, {
      enableSurface: arMode.value === 'surface',
      enableImageTracking: arMode.value === 'image',
      imageTargets: ['frog-card', 'butterfly-card']
    });

    const { scene } = arManager.getXRScene();

    // Initialize trackers
    surfaceTracker = new SurfaceTracker(scene);
    imageTracker = new ImageTracker(scene);

    // Register image targets
    if (props.species) {
      imageTracker.registerTargets([{
        name: `${props.species.id}-card`,
        speciesId: props.species.id,
        modelPath: props.species.modelVariants.low,
        scale: 0.3
      }]);
    }

    surfaceTracker.setOnModelPlaced(() => {
      modelPlaced.value = true;
    });

  } catch (error) {
    console.error('AR initialization failed:', error);
    arSupported.value = false;
  }
});

onUnmounted(() => {
  arManager?.stop();
  surfaceTracker?.dispose();
  imageTracker?.dispose();
});

watch(arMode, () => {
  // Restart AR with new mode
  arManager?.stop();
  surfaceTracker?.dispose();
  imageTracker?.dispose();
  modelPlaced.value = false;
  imageDetected.value = false;
  // Re-initialize with new mode
  onMounted();
});

function resetAR(): void {
  surfaceTracker?.resetPlacement();
  modelPlaced.value = false;
}

function exitAR(): void {
  emit('exit');
}
</script>

<style scoped lang="scss">
.ar-viewer {
  position: fixed;
  inset: 0;
  background: #000;
  z-index: 1000;
}

.ar-canvas {
  width: 100%;
  height: 100%;
}

.ar-mode-toggle {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
}

.ar-instruction {
  position: absolute;
  bottom: 120px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 12px 20px;
  border-radius: 24px;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  z-index: 10;
  white-space: nowrap;
}

.ar-controls {
  position: absolute;
  bottom: 32px;
  right: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  z-index: 10;
}

.ar-not-supported {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.95);
  text-align: center;
  padding: 32px;
  gap: 16px;
  z-index: 20;
}

.slide-up-enter-active,
.slide-up-leave-active {
  transition: all 0.3s ease;
}

.slide-up-enter-from,
.slide-up-leave-to {
  opacity: 0;
  transform: translate(-50%, 20px);
}
</style>

8. Phase 4: Optimization
8.1 Sprint 4.1 - Performance Optimization (Week 8)
Performance Optimization Checklist
3D Model Optimization
[ ] Run DRACO compression on all .glb files
    Command: gltf-pipeline -i model.glb -o model_draco.glb -d
[ ] Generate 3 LOD variants per species (high/med/low)
[ ] Compress textures to KTX2 format
[ ] Use texture atlasing where possible
[ ] Remove unused nodes and animations
[ ] Set target polygon counts:
    - High:   50,000 - 100,000 polygons
    - Medium: 10,000 - 25,000 polygons
    - Low:    2,000  - 5,000  polygons

Runtime Optimization
[ ] Implement LOD switching based on camera distance
[ ] Enable frustum culling on all meshes
[ ] Pool and reuse Three.js objects
[ ] Throttle render loop to 30fps on low-end devices
[ ] Dispose unused textures and geometries
[ ] Implement object pooling for annotation pins

Network Optimization
[ ] Enable HTTP/2 on server
[ ] Use CDN for model delivery
[ ] Implement progressive model loading
[ ] Add range request support for large models
[ ] Gzip/Brotli compress all assets
[ ] Lazy load non-visible species models

Code: Adaptive Render Loop
// src/utils/adaptiveRenderer.ts
export class AdaptiveRenderLoop {
  private targetFPS: number;
  private lastTime = 0;
  private frameInterval: number;
  private animationId: number | null = null;

  constructor(targetFPS = 60) {
    this.targetFPS = targetFPS;
    this.frameInterval = 1000 / targetFPS;
  }

  setTargetFPS(fps: number): void {
    this.targetFPS = fps;
    this.frameInterval = 1000 / fps;
  }

  start(renderFn: (timestamp: number) => void): void {
    const loop = (timestamp: number) => {
      this.animationId = requestAnimationFrame(loop);

      const elapsed = timestamp - this.lastTime;
      if (elapsed < this.frameInterval) return;

      this.lastTime = timestamp - (elapsed % this.frameInterval);
      renderFn(timestamp);
    };

    this.animationId = requestAnimationFrame(loop);
  }

  stop(): void {
    if (this.animationId) {
      cancelAnimationFrame(this.animationId);
      this.animationId = null;
    }
  }

  // Automatically reduce FPS when app is in background
  setupVisibilityOptimization(): void {
    document.addEventListener('visibilitychange', () => {
      if (document.hidden) {
        this.setTargetFPS(0); // Pause
      } else {
        this.setTargetFPS(this.targetFPS);
      }
    });
  }
}

9. Phase 5: Testing & Deployment
9.1 Testing Strategy
Unit Tests

// tests/unit/services/ModelManager.spec.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { ModelManager } from '@/services/three/ModelManager';

describe('ModelManager', () => {
  let manager: ModelManager;

  beforeEach(() => {
    manager = new ModelManager();
  });

  it('returns correct model path for device tier', async () => {
    const variants = {
      high: '/models/frog_high.glb',
      med: '/models/frog_med.glb',
      low: '/models/frog_low.glb'
    };

    // Mock loader
    vi.spyOn(manager as any, 'loadGLTF')
      .mockResolvedValue({ scene: { name: 'test' } });

    await manager.loadSpeciesModel('frog-001', variants, {
      tier: 'low'
    });

    expect((manager as any).loadGLTF)
      .toHaveBeenCalledWith('/models/frog_low.glb', undefined);
  });

  it('caches loaded models', async () => {
    const variants = {
      high: '/models/frog_high.glb',
      med: '/models/frog_med.glb',
      low: '/models/frog_low.glb'
    };

    vi.spyOn(manager as any, 'loadGLTF')
      .mockResolvedValue({ scene: { 
        name: 'test', 
        clone: () => ({ name: 'test-clone' }) 
      }});

    await manager.loadSpeciesModel('frog-001', variants, {
      tier: 'medium'
    });

    await manager.loadSpeciesModel('frog-001', variants, {
      tier: 'medium'
    });

    // Should only call loadGLTF once (cache hit)
    expect((manager as any).loadGLTF)
      .toHaveBeenCalledTimes(1);
  });
});

E2E Tests
// tests/e2e/viewer.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Species Viewer', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/catalog');
  });

  test('loads 3D model on species click', async ({ page }) => {
    await page.click('[data-testid="species-card-frog"]');

    await expect(
      page.locator('[data-testid="species-viewer"]')
    ).toBeVisible();

    // Wait for model to load
    await expect(
      page.locator('[data-testid="viewer-loading"]')
    ).toBeHidden({ timeout: 10000 });
  });

  test('shows annotation pins', async ({ page }) => {
    await page.goto('/species/frog-001');
    await page.waitForSelector('[data-testid="annotation-pin"]');

    const pins = page.locator('[data-testid="annotation-pin"]');
    await expect(pins).toHaveCount(5); // Frog has 5 annotations
  });

  test('opens annotation detail on pin click', async ({ page }) => {
    await page.goto('/species/frog-001');
    await page.waitForSelector('.annotation-label');

    await page.click('.annotation-label >> nth=0');

    await expect(
      page.locator('.annotation-detail-card')
    ).toBeVisible();
  });
});

9.2 Deployment
Mobile Build Commands
# Build web assets
quasar build -m capacitor -T android
quasar build -m capacitor -T ios

# Android
npx cap sync android
npx cap open android
# In Android Studio: Build > Generate Signed APK/AAB

# iOS
npx cap sync ios
npx cap open ios
# In Xcode: Product > Archive > Distribute App

CI/CD Pipeline
# .github/workflows/deploy.yml
name: Build & Deploy

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:unit

  build-web:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npx quasar build -m pwa

      - name: Deploy to Cloudflare Pages
        uses: cloudflare/pages-action@v1
        with:
          apiToken: ${{ secrets.CF_API_TOKEN }}
          accountId: ${{ secrets.CF_ACCOUNT_ID }}
          projectName: species-ar-app
          directory: dist/pwa

  build-android:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - run: npm ci
      - run: npx quasar build -m capacitor -T android

      - name: Build APK
        run: |
          cd android
          ./gradlew assembleRelease

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: species-ar-android
          path: android/app/build/outputs/apk/release/

## 10. Database Schema
10.1 PostgreSQL Schema (Backend)
-- Species table
CREATE TABLE species (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        VARCHAR(255) NOT NULL,
  scientific_name VARCHAR(255) NOT NULL,
  category    VARCHAR(100) NOT NULL,
  description TEXT,
  model_high  TEXT NOT NULL,    -- S3 URL
  model_med   TEXT NOT NULL,
  model_low   TEXT NOT NULL,
  thumbnail   TEXT,
  created_at  TIMESTAMP DEFAULT NOW(),
  updated_at  TIMESTAMP DEFAULT NOW()
);

-- Annotations table
CREATE TABLE annotations (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  species_id  UUID REFERENCES species(id) ON DELETE CASCADE,
  label       VARCHAR(255) NOT NULL,
  description TEXT,
  position_x  DECIMAL(10, 6) NOT NULL,
  position_y  DECIMAL(10, 6) NOT NULL,
  position_z  DECIMAL(10, 6) NOT NULL,
  color       VARCHAR(7) DEFAULT '#FF4444',
  media_url   TEXT,
  category    VARCHAR(100),
  created_at  TIMESTAMP DEFAULT NOW(),
  updated_at  TIMESTAMP DEFAULT NOW()
);

-- Users table
CREATE TABLE users (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email       VARCHAR(255) UNIQUE NOT NULL,
  name        VARCHAR(255),
  role        VARCHAR(50) DEFAULT 'student',
  created_at  TIMESTAMP DEFAULT NOW()
);

-- User progress
CREATE TABLE user_progress (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
  species_id  UUID REFERENCES species(id) ON DELETE CASCADE,
  viewed_at   TIMESTAMP DEFAULT NOW(),
  annotations_viewed INTEGER DEFAULT 0,
  ar_viewed   BOOLEAN DEFAULT FALSE,
  UNIQUE(user_id, species_id)
);

-- Image targets
CREATE TABLE image_targets (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  species_id  UUID REFERENCES species(id) ON DELETE CASCADE,
  target_name VARCHAR(255) UNIQUE NOT NULL,
  target_image_url TEXT NOT NULL,
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_annotations_species 
  ON annotations(species_id);
CREATE INDEX idx_species_category 
  ON species(category);
CREATE INDEX idx_user_progress_user 
  ON user_progress(user_id);
CREATE INDEX idx_species_updated 
  ON species(updated_at);


11. API Design
11.1 REST API Endpoints
BASE URL: https://api.speciesar.edu/v1

AUTH
  POST   /auth/login
  POST   /auth/logout
  POST   /auth/refresh
  GET    /auth/me

SPECIES
  GET    /species                    # List all species
  GET    /species?category=amphibian # Filter by category
  GET    /species?updated_since=ISO  # Delta sync
  GET    /species/:id                # Get single species
  POST   /species                    # Create (admin)
  PUT    /species/:id                # Update (admin)
  DELETE /species/:id                # Delete (admin)

ANNOTATIONS
  GET    /species/:id/annotations    # Get all annotations
  POST   /species/:id/annotations    # Create annotation
  PUT    /annotations/:id            # Update annotation
  DELETE /annotations/:id            # Delete annotation
  GET    /annotations?updated_since  # Delta sync

IMAGE TARGETS
  GET    /image-targets              # All targets
  GET    /image-targets/:speciesId   # By species
  POST   /image-targets              # Create target

USER PROGRESS
  GET    /progress                   # My progress
  POST   /progress                   # Log view
  GET    /progress/stats             # Statistics

11.2 API Response Format
// Standard API Response
interface APIResponse<T> {
  success: boolean;
  data: T;
  meta?: {
    total?: number;
    page?: number;
    perPage?: number;
    lastUpdated?: string;
  };
  error?: {
    code: string;
    message: string;
    details?: any;
  };
}

// Example Species Response
interface SpeciesResponse {
  id: string;
  name: string;
  scientificName: string;
  category: string;
  description: string;
  modelVariants: {
    high: string;   // CDN URL
    med: string;
    low: string;
  };
  thumbnailUrl: string;
  annotationsCount: number;
  updatedAt: string;
}

##12. Performance Benchmarks
12.1 Target Benchmarks
LOAD PERFORMANCE
┌─────────────────────────────────────────────────────┐
│ Device Tier    │ Initial Load │ Model Load │ FPS    │
├────────────────┼──────────────┼────────────┼────────┤
│ High-end       │ < 2s         │ < 2s       │ 60fps  │
│ Mid-range      │ < 3s         │ < 3s       │ 45fps  │
│ Low-end        │ < 5s         │ < 5s       │ 30fps  │
└─────────────────────────────────────────────────────┘

3D MODEL SIZE TARGETS
┌─────────────────────────────────────────────────────┐
│ Quality   │ Max Polygons │ Max File Size │ Textures │
├───────────┼──────────────┼───────────────┼──────────┤
│ High      │ 100,000      │ 15 MB         │ 2K/4K    │
│ Medium    │ 25,000       │ 5 MB          │ 1K       │
│ Low       │ 5,000        │ 1 MB          │ 512px    │
└─────────────────────────────────────────────────────┘

MEMORY LIMITS
┌─────────────────────────────────────────────────────┐
│ Device Tier    │ Max JS Heap │ Max Texture RAM       │
├────────────────┼─────────────┼──────────────────────┤
│ High-end       │ 512 MB      │ 256 MB                │
│ Mid-range      │ 256 MB      │ 128 MB                │
│ Low-end        │ 128 MB      │ 64 MB                 │
└─────────────────────────────────────────────────────┘

OFFLINE STORAGE
┌─────────────────────────────────────────────────────┐
│ Content            │ Size per Species               │
├────────────────────┼────────────────────────────────┤
│ All model variants │ ~21 MB                         │
│ Low model only     │ ~1 MB                          │
│ Metadata + data    │ ~10 KB                         │
│ Thumbnails         │ ~100 KB                        │
└─────────────────────────────────────────────────────┘

## 13. Risk Register
| Risk ID | Risk | Impact | Probability | Mitigation |
|---------|------|--------|-------------|------------|
| R01 | 8th Wall license cost exceeds budget | High | Medium | Negotiate EDU pricing; evaluate WebXR fallback. |
| R02 | 3D models are too large for low-end devices | High | High | Compress models using DRACO; serve adaptive quality assets; lazy load models. |
| R03 | AR is not supported on all target devices | High | Medium | Always provide a standard 3D viewer as a fallback. |
| R04 | iOS PWA offline limitations | Medium | High | Ship the iOS version as a native Capacitor app. |
| R05 | 8th Wall requires HTTPS during development | Low | High | Set up ngrok or a local SSL certificate from the beginning. |
| R06 | IndexedDB storage quota is exceeded | Medium | Medium | Warn users when storage is nearly full; allow selective downloads; remove old cached data. |
| R07 | Three.js version introduces breaking changes | Low | Low | Lock the dependency version and thoroughly test before upgrading. |
| R08 | Poor 8th Wall image tracking accuracy | Medium | Medium | Use high-contrast image targets and test under different lighting conditions. |
| R09 | WebGL context is lost on mobile devices | Medium | Medium | Implement a WebGL context restoration handler. |
| R10 | Large application bundle size | Medium | Medium | Apply code splitting and lazy-load the AR module. |

## 14. Timeline & Milestones
PHASE 1: Foundation & 3D Viewer          Weeks 1-3
──────────────────────────────────────────────────
Week 1  │ Project setup, Capacitor config,
        │ Device detection system
Week 2  │ Three.js core, Scene manager,
        │ Model loading, LOD system
Week 3  │ Annotation system, Viewer UI,
        │ Species catalog page
        │
        ▼ MILESTONE 1: 3D Viewer Demo Ready

PHASE 2: Offline & Sync                  Weeks 4-5
──────────────────────────────────────────────────
Week 4  │ Dexie setup, Local DB schema,
        │ Model download manager
Week 5  │ Sync engine, Background sync,
        │ Offline UI indicators
        │
        ▼ MILESTONE 2: Offline Mode Working

PHASE 3: AR Features                     Weeks 6-7
──────────────────────────────────────────────────
Week 6  │ 8th Wall integration, AR Manager,
        │ Surface detection mode
Week 7  │ Image tracking mode, AR UI,
        │ AR annotations overlay
        │
        ▼ MILESTONE 3: AR Demo Ready

PHASE 4: Optimization                    Week 8
──────────────────────────────────────────────────
Week 8  │ 3D model compression, LOD tuning,
        │ Low-end device testing + fixes
        │ Memory profiling + leak fixes
        │
        ▼ MILESTONE 4: Performance Targets Met

PHASE 5: Testing & Launch                Weeks 9-10
──────────────────────────────────────────────────
Week 9  │ Unit tests, E2E tests,
        │ Cross-device testing
Week 10 │ Bug fixes, App Store submission,
        │ Play Store submission, Web deploy
        │
        ▼ MILESTONE 5: Production Launch v1.0

Appendix: Environment Variables
# .env.development
VITE_API_BASE_URL=https://localhost:3000/v1
VITE_CDN_URL=https://localhost:3000/assets
VITE_8THWALL_KEY=your_8thwall_app_key_here
VITE_APP_ENV=development
VITE_ENABLE_AR=true
VITE_ENABLE_OFFLINE=true

# .env.production
VITE_API_BASE_URL=https://api.speciesar.edu/v1
VITE_CDN_URL=https://cdn.speciesar.edu
VITE_8THWALL_KEY=your_8thwall_app_key_here
VITE_APP_ENV=production
VITE_ENABLE_AR=true
VITE_ENABLE_OFFLINE=true

Document Version: 1.0
Stack: Quasar v2 + Three.js r158+ + 8th Wall + Capacitor v5
Total Estimated Timeline: 10 Weeks