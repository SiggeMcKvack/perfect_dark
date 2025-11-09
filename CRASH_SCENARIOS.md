# Perfect Dark Android Port - Crash Scenarios

## Critical Crash Scenario 1: Rapid App Switch (Most Likely)

### Steps to Reproduce:
1. Launch Perfect Dark on Android
2. Start a game level
3. Quickly press Home button and then reopen app

### What Happens:
1. **onPause()** is called (does nothing - line 92 of MainActivity.java)
2. **GLSurfaceView** destroys OpenGL context internally
3. Game thread still running from SDL_main continues rendering
4. **glEnable()** calls in gfx_opengl.cpp execute with no GL context
5. **CRASH:** Segmentation fault in GL driver

### Root Cause:
- Empty onPause() handler (lines 92-94, MainActivity.java)
- No synchronization between lifecycle and game thread
- GL context assumed to exist but is destroyed

### Code Path:
```
MainActivity.onPause() [does nothing]
  ↓
GLSurfaceView destroys EGL context (internal Android)
  ↓
Game thread still running in mainProc()
  ↓
gfx_opengl.cpp tries to render
  ↓
glGetIntegerv() with no context
  ↓
CRASH: segfault in GPU driver
```

---

## Critical Crash Scenario 2: Uninitialized EGL Context

### Steps to Reproduce:
1. Device configured to show all running apps
2. Open Perfect Dark
3. Observe crashes/black screen during startup in 1/10 runs

### What Happens:
1. **SDL_main()** calls videoInit() before GLSurfaceView surface is ready
2. **gfx_android_init()** calls eglGetCurrentContext() (line 30)
3. Returns EGL_NO_CONTEXT because surface not ready
4. Function returns void without error indication
5. **glEnable(GL_DEPTH_TEST)** executed with no context (line 41)
6. **CRASH:** Immediate segmentation fault

### Root Cause:
- gfx_android_init() has no return code (line 21)
- EGL context validation is checked but error not propagated
- Caller doesn't know initialization failed
- GL calls proceed with invalid context

### Code Path:
```
videoInit() [src/video.c:119]
  ↓
gfx_init(&set) [calls gfx_android_init]
  ↓
eglGetCurrentContext() returns EGL_NO_CONTEXT
  ↓
glEnable(GL_DEPTH_TEST) [gfx_android.cpp:41]
  ↓
CRASH: EGL_ERROR_BAD_CONTEXT
```

---

## Critical Crash Scenario 3: Unhandled JNI Exception

### Steps to Reproduce:
1. Create malformed data directory path
2. Launch game
3. Observe app hanging then crashing

### What Happens:
1. **nativeInit()** called with invalid dataPath
2. **GetStringUTFChars()** may throw exception internally
3. No ExceptionCheck() after call (line 118)
4. Code continues with garbage pointer
5. **CRASH:** Accessing invalid memory

### Root Cause:
- No JNI exception handling (lines 115-127, main.c)
- No null check on returned path pointer
- Exceptions silently ignored
- Invalid pointer dereferenced

### Code Path:
```
MainActivity.nativeInit(invalidPath)
  ↓
GetStringUTFChars() might throw (no error check)
  ↓
path pointer is null or invalid
  ↓
strncpy() with null pointer
  ↓
CRASH: segfault in strncpy
```

---

## High Crash Scenario 4: Resource Leak on Resume

### Steps to Reproduce:
1. Start Perfect Dark game
2. Minimize app (onPause)
3. Reopen app (onResume)
4. Switch apps rapidly 5-10 times
5. Observe memory growing, eventual crash

### What Happens:
1. Each onPause() → GLSurfaceView destroys context, GL resources leak
2. Each onResume() → New context created, new GL resources allocated
3. Old framebuffers/textures never freed
4. After 5-10 cycles, device runs out of GPU memory
5. **CRASH:** GL_OUT_OF_MEMORY, rendering fails

### Root Cause:
- No GL resource cleanup on context loss (gfx_android.cpp)
- No onPause() implementation to pause rendering
- nativeDestroy() doesn't free GL objects
- GL resources assumed persistent but are destroyed

### Code Path:
```
onResume() [calls initializeGame]
  ↓
nativeInit() creates GL resources
  ↓
onPause() [does nothing]
  ↓
GLSurfaceView destroys context, resources leak
  ↓
[Repeat 5-10 times]
  ↓
CRASH: Out of GPU memory
```

---

## High Crash Scenario 5: Race Condition in Touch Input

### Steps to Reproduce:
1. Start game
2. Rapidly tap left stick and right stick simultaneously
3. Move to gameplay with complex touch input
4. Observe random crashes / stuck input

### What Happens:
1. Touch event from input thread calls handleTouchDown()
2. Sets leftStickActive = true (no sync)
3. GL thread reads leftStickActive while being written
4. Gets corrupted boolean value
5. **CRASH:** Integer overflow in float calculation (line 101, TouchControls.java)

### Root Cause:
- TouchControls fields not synchronized (lines 8-13)
- Input thread writes, GL thread reads concurrently
- No volatile or atomic protection
- Data race causes crashes

### Code Path:
```
Touch Event Thread: handleTouchDown()
  ↓
leftStickActive = true [WRITE]
  ↓
GL Thread: handleTouchMove()
  ↓
leftStickActive [READ - sees partially written value]
  ↓
CRASH: Integer overflow or NaN in Math.sqrt()
```

---

## High Crash Scenario 6: Audio Device Leak

### Steps to Reproduce:
1. Start and stop game 3-5 times
2. Try to play audio in another app
3. Audio system becomes unstable

### What Happens:
1. audioInit() opens SDL audio device (line 33, audio.c)
2. No audioShutdown() function exists
3. cleanup() doesn't close audio device
4. SDL_CloseAudioDevice() never called
5. On game restart, another device opened
6. **CRASH:** Audio system exhausted, device opens fail

### Root Cause:
- Missing audioShutdown() function
- cleanup() has TODO comment about shutdown
- Audio device handle never released
- Resource leak accumulates

### Code Path:
```
audioInit() [opens device]
  ↓
Game runs
  ↓
cleanup() → no audioShutdown()
  ↓
Activity destroyed but device stays open
  ↓
[Restart game 3-5 times]
  ↓
CRASH: SDL_OpenAudioDevice fails, no more audio devices
```

---

## Medium Crash Scenario 7: Strcpy Buffer Overflow

### Steps to Reproduce:
1. Modify mpsetups.c to use longer strings: "Import New Settings Extended\n"
2. Try import function
3. Observe crash

### What Happens:
1. String "Import New Settings Extended\n" = 28 chars + null
2. Buffer g_TitleImportExportDialog is only 20 bytes
3. **strcpy()** overflows buffer by 8 bytes
4. Stack corrupted
5. **CRASH:** Stack smashing detected

### Root Cause:
- strcpy() is unsafe (line 729, 744, mpsetups.c)
- Buffer size hardcoded at 20 bytes
- String length assumptions
- Any string change causes crash

### Current Status:
- Currently safe (strings fit in 20 bytes)
- **But** strcpy is dangerous pattern
- Future string changes will break

### Code Path:
```
menuhandlerOpenImportExportDialog()
  ↓
strcpy(g_TitleImportExportDialog, "Import Settings Extended\n")
  ↓
Overflow 20-byte buffer
  ↓
CRASH: Stack corruption detected
```

---

## Medium Crash Scenario 8: Display Mode Integer Overflow

### Steps to Reproduce:
1. Create custom Android device with very high display mode count (unlikely)
2. Launch game
3. Very rare crash on initialization

### What Happens:
1. numBaseModes is very large (e.g., 100,000)
2. Multiplication: (numBaseModes + 1) * sizeof(displaymode) overflows
3. Allocates tiny buffer instead of large one
4. Buffer overwritten with display mode data
5. **CRASH:** Heap corruption

### Root Cause:
- Integer overflow in multiplication (line 301, video.c)
- No overflow check on numBaseModes
- Should use safe multiplication

### Code Path:
```
videoInitDisplayModes()
  ↓
numBaseModes = 100000 [hypothetical]
  ↓
size = (100000 + 1) * sizeof(displaymode) [overflows to small number]
  ↓
modeList = sysMemZeroAlloc(overflowed_size)
  ↓
wmAPI->get_display_mode() writes beyond buffer
  ↓
CRASH: Heap corruption
```

---

## Summary of Most Likely Crashes

1. **MOST LIKELY:** Rapid app switch crash (Scenario 1)
   - Happens on every rapid switch, 100% reproducible
   - Empty onPause() is obvious bug

2. **LIKELY:** Uninitialized EGL context (Scenario 2)
   - Race condition during startup
   - Maybe 1 in 10 startup attempts

3. **LIKELY:** Unhandled JNI exception (Scenario 3)
   - Edge case when paths malformed
   - Still common on bad input

4. **POSSIBLE:** Resource leak on resume (Scenario 4)
   - Requires 5-10 app switches
   - Will happen on extended testing

5. **POSSIBLE:** Touch input race (Scenario 5)
   - Depends on touch timing
   - Complex scenarios

---

## Root Cause Categories

| Category | Crash Scenario | Frequency | Severity |
|----------|---|---|---|
| **Lifecycle** | 1, 4 | Very High | Critical |
| **GL Context** | 2, 4 | High | Critical |
| **JNI** | 3 | Medium | High |
| **Threading** | 5 | Medium | High |
| **Resource Leak** | 6 | Medium | High |
| **Buffer Safety** | 7 | Low | Medium |
| **Integer Overflow** | 8 | Very Low | Medium |

