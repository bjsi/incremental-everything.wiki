## shouldUseLightMode() Decision Flow

```
┌─────────────────────────────────────────────────────────────┐
│         User Opens RemNote Plugin / Component Loads         │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
            ┌────────────────────────┐
            │ Call shouldUseLightMode│
            │      (plugin)          │
            └────────────┬───────────┘
                         │
                         ▼
            ┌────────────────────────┐
            │ Check: Performance     │
            │ setting === 'light'?   │
            └──────┬─────────────┬───┘
                   │ YES         │ NO
                   ▼             ▼
            [USE LIGHT MODE]     │
                                 │
                    ┌────────────▼──────────────┐
                    │ Check: Is Mobile Device?  │
                    │ (iOS or Android)          │
                    └──────┬─────────────┬──────┘
                           │ YES         │ NO
                           ▼             │
            ┌──────────────────────┐    │
            │ Check: alwaysUseLight│    │
            │ ModeOnMobile enabled?│    │
            └──────┬───────────┬───┘    │
                   │ YES       │ NO     │
                   ▼           │        │
            [USE LIGHT MODE]   │        │
                               │        │
                    ┌──────────▼────────▼──────────┐
                    │ Check: Is Web Platform?      │
                    │ (browser vs desktop app)     │
                    └──────┬─────────────┬─────────┘
                           │ YES         │ NO
                           ▼             │
            ┌──────────────────────┐    │
            │ Check: alwaysUseLight│    │
            │ ModeOnWeb enabled?   │    │
            └──────┬───────────┬───┘    │
                   │ YES       │ NO     │
                   ▼           │        │
            [USE LIGHT MODE]   │        │
                               │        │
                    ┌──────────▼────────▼──────────┐
                    │      USE FULL MODE           │
                    └──────────────────────────────┘
```

## Startup Detection Flow

```
┌────────────────────────────────────────────────┐
│        Plugin Activates (onActivate)           │
└───────────────────┬────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────┐
│     handleMobileDetectionOnStartup(plugin)              │
├─────────────────────────────────────────────────────────┤
│  1. Detect OS (iOS/Android/Windows/Mac/Linux)          │
│  2. Detect Platform (web/app)                          │
│  3. Store in SESSION storage (device-specific):        │
│     - isMobileDeviceKey = true/false                   │
│     - isWebPlatformKey = true/false                    │
│  4. Store in SYNCED storage (for history):             │
│     - lastDetectedOSKey = current OS                   │
│     - lastDetectedPlatformKey = current platform       │
└───────────────────┬─────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌──────────────┐    ┌───────────────────┐
│ Mobile?      │    │ Web Platform?     │
│ (iOS/Android)│    │ (browser)         │
└──────┬───────┘    └────────┬──────────┘
       │ YES                  │ YES
       ▼                      ▼
┌──────────────────┐  ┌──────────────────────┐
│ Show toast:      │  │ Show toast:          │
│ "📱 iOS detected"│  │ "🌐 Web Browser on   │
│ with mode info   │  │  Windows" + mode     │
└──────────────────┘  └──────────────────────┘
```

## Storage Architecture

```
SESSION STORAGE (per-device, doesn't sync)
┌────────────────────────────────────────┐
│  isMobileDeviceKey: boolean            │  ← Used by shouldUseLightMode()
│  isWebPlatformKey: boolean             │  ← Used by shouldUseLightMode()
└────────────────────────────────────────┘

SYNCED STORAGE (cross-device)
┌────────────────────────────────────────┐
│  lastDetectedOSKey: string             │  ← For tracking changes
│  lastDetectedPlatformKey: Platform     │  ← For tracking changes
└────────────────────────────────────────┘

SETTINGS (user preferences)
┌────────────────────────────────────────┐
│  performanceMode: 'light' | 'full'     │  ← Master setting
│  alwaysUseLightModeOnMobileId: bool    │  ← Mobile override
│  alwaysUseLightModeOnWebId: bool       │  ← Web override (NEW)
└────────────────────────────────────────┘
```

## Platform Combinations

```
╔═══════════════════╦════════════╦═══════════╦═════════════════╗
║   Operating       ║  Platform  ║  Device   ║  Default Mode   ║
║   System          ║            ║  Type     ║  (recommended)  ║
╠═══════════════════╬════════════╬═══════════╬═════════════════╣
║ iOS               ║  app       ║  Mobile   ║  Light          ║
║ Android           ║  app       ║  Mobile   ║  Light          ║
║ Windows           ║  web       ║  Desktop  ║  Light (NEW)    ║
║ Mac               ║  web       ║  Desktop  ║  Light (NEW)    ║
║ Linux             ║  web       ║  Desktop  ║  Light (NEW)    ║
║ Windows           ║  app       ║  Desktop  ║  Full           ║
║ Mac               ║  app       ║  Desktop  ║  Full           ║
║ Linux             ║  app       ║  Desktop  ║  Full           ║
╚═══════════════════╩════════════╩═══════════╩═════════════════╝
```

## Component Usage Pattern

```
┌─────────────────────────────────────────────────────┐
│  Any Component (Widget/Popup/Command)               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  const useLightMode = await shouldUseLightMode(    │
│    plugin                                           │
│  );                                                 │
│                                                     │
│  if (useLightMode) {                                │
│    // Use optimized, fast path                     │
│    // Skip expensive operations                    │
│    // Use lighter caching                          │
│  } else {                                           │
│    // Use full-featured path                       │
│    // Run comprehensive operations                 │
│    // Use full caching                             │
│  }                                                  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## Real-World Example: answer_buttons.tsx

```
User clicks "Done (untag)" button
           │
           ▼
┌──────────────────────────────┐
│ handleCardPriorityInheritance│
├──────────────────────────────┤
│ Check existing priority      │
│          │                   │
│          ▼                   │
│ const useLightMode =         │
│   await shouldUseLightMode() │
│          │                   │
│     ┌────┴────┐              │
│     │ Light?  │              │
│     └─┬─────┬─┘              │
│ YES   │     │  NO            │
│   ┌───▼─┐   ▼────────┐       │
│   │Skip │   │ Check  │       │
│   │card │   │ cards  │       │
│   │check│   │ in Rem │       │
│   │     │   │ and    │       │
│   │Set  │   │ 3 level│       │
│   │prio │   │ descend│       │
│   │NOW  │   │        │       │
│   └─────┘   └────────┘       │
│   ⚡Fast     🔍 Thorough      │
└──────────────────────────────┘
```
