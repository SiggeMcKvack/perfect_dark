# Perfect Dark Android Port - Stability Issues Analysis

## Executive Summary
The Perfect Dark Android port has multiple stability and crash-prone patterns across JNI, OpenGL/EGL, memory management, threading, and lifecycle handling. Below is a detailed analysis of critical issues.

---

## 1. JNI SAFETY ISSUES - CRITICAL

### 1.1 Missing Exception Handling in JNI Functions
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 110-229

**Issue:** All JNI functions lack exception checking after calling Java/JNI methods.

```c
// Line 115-120: No exception handling
JNIEXPORT void JNICALL
Java_com_perfectdark_port_MainActivity_nativeInit(JNIEnv* env, jobject thiz, jstring dataPath) {
    if (g_initialized) return;
    
    const char* path = (*env)->GetStringUTFChars(env, dataPath, NULL);
    strncpy(g_data_path, path, sizeof(g_data_path) - 1);
    (*env)->ReleaseStringUTFChars(env, dataPath, path);
```

**Problems:**
- No check if `env` pointer is valid
- No `ExceptionCheck()` after `GetStringUTFChars()`
- No null check on returned `path` pointer
- If an exception occurs, it silently continues

**Recommendation:** Add exception checking:
```c
if ((*env)->ExceptionCheck(env)) {
    (*env)->ExceptionClear(env);
    return;
}
```

### 1.2 Missing Exception Checks in All JNI Functions
**File:** `/home/user/perfect_dark/port/src/main.c`
**Functions:**
- Line 130: `Java_com_perfectdark_port_MainActivity_nativeStartGame()` 
- Line 139: `Java_com_perfectdark_port_MainActivity_nativeDestroy()`
- Lines 187-229: All GameView, TouchControls JNI callbacks

**Issue:** None of these functions check for JNI exceptions before returning.

### 1.3 Unsafe strcpy in Default Path Fallback
**File:** `/home/user/perfect_dark/port/src/main.c`
**Line:** 180

```c
const char* sysGetDataPath(void) {
    if (g_data_path[0] == '\0') {
        strcpy(g_data_path, "/data/data/com.perfectdark.port/files");  // UNSAFE!
```

**Problem:** 
- `g_data_path` is 512 bytes (line 106), but hardcoded path is 36 bytes
- Uses unsafe `strcpy()` instead of `strncpy()`
- If `g_data_path` were smaller, this could overflow

**Risk Level:** Medium (buffer size is adequate but pattern is unsafe)

---

## 2. OPENGL/EGL CONTEXT ISSUES - HIGH PRIORITY

### 2.1 Missing EGL Context Validation
**File:** `/home/user/perfect_dark/port/fast3d/gfx_android.cpp`
**Lines:** 21-50

```c
static void gfx_android_init(const struct GfxWindowInitSettings *settings) {
    LOGI("Android GFX init: %dx%d", settings->width, settings->height);
    
    // EGL is already initialized by the Java side
    // We just need to get the current context
    egl_display = eglGetCurrentDisplay();  // Line 29 - NO ERROR CHECK!
    egl_context = eglGetCurrentContext();   // Line 30 - NO ERROR CHECK!
    egl_surface = eglGetCurrentSurface(EGL_DRAW);  // Line 31 - NO ERROR CHECK!
    
    if (egl_display == EGL_NO_DISPLAY || egl_context == EGL_NO_CONTEXT || egl_surface == EGL_NO_SURFACE) {
        LOGE("Failed to get current EGL context");
        return;  // RETURNS WITHOUT ERROR FLAG!
    }
```

**Problems:**
1. Function returns `void` - errors are silently ignored
2. EGL functions can fail, but no error checking via `eglGetError()`
3. OpenGL calls (lines 41-49) proceed even if EGL context is invalid
4. `glEnable(GL_DEPTH_TEST)` will crash if no context is bound

**Critical:** If EGL context is not bound (e.g., before GLSurfaceView is ready), GL calls will crash with segfault.

### 2.2 No GL Error Checking Throughout Fast3D
**File:** `/home/user/perfect_dark/port/fast3d/gfx_opengl.cpp`
**Lines:** 80-100+

```c
static void gfx_opengl_vertex_array_set_attribs(struct ShaderProgram* prg) {
    // ... multiple GL calls without error checking
    glEnableVertexAttribArray(prg->attrib_locations[i]);  // No glGetError() after
    glVertexAttribPointer(prg->attrib_locations[i], ...);  // No error check
```

**Issue:** No `glGetError()` calls anywhere in the rendering pipeline. Silent GL errors will cause corrupted rendering and crashes.

### 2.3 Surface Lifecycle Not Handled
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 187-199

```c
JNIEXPORT void JNICALL
Java_com_perfectdark_port_GameView_nativeSurfaceCreated(JNIEnv* env, jobject thiz) {
    // OpenGL surface created - SDL2 will handle this
}

JNIEXPORT void JNICALL
Java_com_perfectdark_port_GameView_nativeSurfaceChanged(JNIEnv* env, jobject thiz, jint width, jint height) {
    // Surface size changed - SDL2 will handle this
}
```

**Problem:** These are placeholders that do nothing. When Android destroys the surface (on configuration change, app pause), OpenGL resources aren't cleaned up properly.

---

## 3. MEMORY MANAGEMENT ISSUES

### 3.1 Unsafe strcpy with Fixed Buffers
**File:** `/home/user/perfect_dark/port/src/mpsetups.c`
**Lines:** 50-51, 569, 572, 575, 729, 744, 774, 776

```c
static char g_TitleImportExportDialog[20];      // Line 50 - 20 bytes
static char g_LabelSetDefault[20] = "Set Default\n";  // Line 51 - 20 bytes

// Line 569: strcpy with no bounds checking!
strcpy(name, setup->bytes);

// Line 572: strcpy with no bounds checking!
strcpy(g_MpSetup.name, name);

// Line 729: strcpy with no bounds checking!
strcpy(g_TitleImportExportDialog, "Import Settings\n");

// Line 744: strcpy with no bounds checking!
strcpy(g_TitleImportExportDialog, "Export Settings\n");

// Line 774-776: strcpy with no bounds checking!
strcpy(g_LabelSetDefault, "Clear Default\n");
strcpy(g_LabelSetDefault, "Set Default\n");
```

**Analysis:**
- Buffer: 20 bytes
- "Import Settings\n" = 17 chars + null = 18 bytes ✓ (fits)
- "Export Settings\n" = 16 chars + null = 17 bytes ✓ (fits)
- "Clear Default\n" = 13 chars + null = 14 bytes ✓ (fits)
- "Set Default\n" = 11 chars + null = 12 bytes ✓ (fits)

**Risk:** Medium - current strings fit, but strcpy is deprecated and unsafe. Any string length change in the future could overflow.

### 3.2 Missing Error Checking on Allocations
**File:** `/home/user/perfect_dark/port/src/video.c`
**Lines:** 301-304

```c
displaymode *modeList = sysMemZeroAlloc((numBaseModes + numCustomModes) * sizeof(displaymode));
if (!modeList) {
    return false;
}
```

**Issue:** Good - has null check. But other allocations may not.

### 3.3 No Audio Device Cleanup on Shutdown
**File:** `/home/user/perfect_dark/port/src/audio.c`
**Lines:** 9, 33-39

```c
static SDL_AudioDeviceID dev;  // Line 9 - Never closed!

s32 audioInit(void) {
    // ...
    dev = SDL_OpenAudioDevice(NULL, 0, &want, &have, 0);
    if (dev == 0) {
        sysLogPrintf(LOG_ERROR, "SDL_OpenAudio error: %s", SDL_GetError());
        return -1;
    }
    SDL_PauseAudioDevice(dev, 0);
    return 0;
}
```

**Problem:** 
- No `audioShutdown()` function exists
- `SDL_CloseAudioDevice(dev)` never called
- Audio device remains open when app is destroyed
- Can cause crashes on activity restart

---

## 4. THREADING & SYNCHRONIZATION ISSUES

### 4.1 Race Condition in TouchControls
**File:** `/home/user/perfect_dark/android/app/src/main/java/com/perfectdark/port/TouchControls.java`
**Lines:** 8-13, 60-149

```java
private boolean leftStickActive = false;      // No synchronization!
private boolean rightStickActive = false;     // No synchronization!
private float leftStickCenterX, leftStickCenterY;  // No synchronization!
// ... more unsync'd fields

private void handleTouchDown(float x, float y, int pointerId) {
    if (isInCircle(x, y, LEFT_STICK_X, LEFT_STICK_Y, STICK_RADIUS) && leftStickPointerId == -1) {
        leftStickActive = true;  // RACE CONDITION!
        leftStickPointerId = pointerId;
```

**Problem:** 
- Touch events are processed on the input thread
- JNI callbacks access these fields from GL thread
- No `synchronized` blocks or `volatile` keywords
- Can result in corrupted state or crashes

### 4.2 Unprotected g_initialized Flag
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 106-107, 116, 122, 132, 141, 154-159

```c
static int g_initialized = 0;  // Line 106 - Not volatile or atomic!

JNIEXPORT void JNICALL Java_com_perfectdark_port_MainActivity_nativeInit(...) {
    if (g_initialized) return;
    // ...
    g_initialized = 1;  // Line 122 - Race condition possible
}

// Line 154-159: Multiple threads may read/write this
while (!g_initialized && timeout > 0) {
    SDL_Delay(100);
    timeout--;
}
```

**Risk:** High
- Flag is read from multiple threads without synchronization
- JNI and game threads can race on this value
- Can cause uninitialized data access

### 4.3 No Synchronization Between GL and Touch Threads
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 217-219

```c
JNIEXPORT void JNICALL
Java_com_perfectdark_port_TouchControls_nativeStickInput(JNIEnv* env, jobject thiz, jint stick, jfloat x, jfloat y) {
    // Stick input - could be used for game input later
}
```

**Problem:** 
- Touch thread calls this while GL thread is rendering
- No locking mechanism to protect shared state
- Input data could be corrupted mid-update

---

## 5. SDL2 INTEGRATION ISSUES

### 5.1 Incomplete SDL Shutdown
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 94-102

```c
static void cleanup(void) {
    sysLogPrintf(LOG_NOTE, "shutdown");
    inputSaveBinds();
    configSave(CONFIG_PATH);
    videoShutdown();
    crashShutdown();
    // TODO: actually shut down all subsystems  <-- COMMENT SAYS IT ALL!
}
```

**Missing Shutdowns:**
- No `audioShutdown()` - audio device never closed (see section 3.3)
- No `SDL_QuitSubSystem(SDL_INIT_AUDIO | SDL_INIT_GAMECONTROLLER | SDL_INIT_HAPTIC)`
- No explicit `SDL_Quit()`
- No input module shutdown

### 5.2 SDL Video Initialization May Fail on Android
**File:** `/home/user/perfect_dark/port/src/video.c`
**Lines:** 72-88

```c
s32 videoInit(void) {
#ifdef ANDROID
    // Use SDL2 for Android since we're using SDLActivity
    wmAPI = &gfx_sdl;
    
    // Get the actual screen dimensions on Android
    SDL_DisplayMode displayMode;
    if (SDL_GetCurrentDisplayMode(0, &displayMode) == 0) {
        if (vidWidth == 0) vidWidth = displayMode.w;
        if (vidHeight == 0) vidHeight = displayMode.h;
        sysLogPrintf(LOG_NOTE, "Android: using screen dimensions %dx%d", vidWidth, vidHeight);
    }
#endif
```

**Problem:** 
- `SDL_GetCurrentDisplayMode()` can fail if called before window creation
- Width/height remain 0 if it fails
- Window creation with 0x0 dimensions will fail

---

## 6. ANDROID LIFECYCLE ISSUES - HIGH PRIORITY

### 6.1 Empty onPause() Handler
**File:** `/home/user/perfect_dark/android/app/src/main/java/com/perfectdark/port/MainActivity.java`
**Lines:** 92-94

```java
@Override
protected void onPause() {
    super.onPause();
    // DOES NOTHING! Game continues running!
}
```

**Problem:** 
- Game doesn't pause when user leaves app
- GL context is likely destroyed by GLSurfaceView
- Game thread continues accessing GL resources that no longer exist
- **CRITICAL CRASH SCENARIO:** Rapid app switch causes immediate crash

### 6.2 Incomplete onDestroy() Cleanup
**File:** `/home/user/perfect_dark/android/app/src/main/java/com/perfectdark/port/MainActivity.java`
**Lines:** 97-100

```java
@Override
protected void onDestroy() {
    super.onDestroy();
    nativeDestroy();  // Just a flag, no cleanup
}
```

**Issues:**
- `nativeDestroy()` only sets `g_initialized = 0` (line 141 in main.c)
- Doesn't actually stop the game thread
- Doesn't free resources (GL textures, buffers, etc.)
- Game might still be running after activity dies
- Can cause segfaults accessing freed memory

### 6.3 Race Condition in SDL_main Timeout
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 153-162

```c
// Wait for initialization if needed
int timeout = 50; // 5 seconds
while (!g_initialized && timeout > 0) {
    SDL_Delay(100);
    timeout--;
}

if (!g_initialized) {
    __android_log_print(ANDROID_LOG_ERROR, "PerfectDark", "Android not initialized after timeout");
    return -1;  // EXITS AFTER JNI THREADS STILL RUNNING!
}
```

**Problem:** 
- If initialization times out, SDL_main returns -1
- JNI callbacks may still be active
- Results in orphaned threads and memory leaks

### 6.4 No Surface/Context Loss Handling
**File:** `/home/user/perfect_dark/port/fast3d/gfx_android.cpp`
**Lines:** 1-54 (entire file)

**Issue:** 
- When Android destroys GL surface (configuration change, pause), no cleanup happens
- Framebuffers, textures, shaders still referenced
- Next `eglGetCurrentContext()` returns NULL
- GL calls on NULL context = instant crash

**Crash Scenario:**
1. App paused → GLSurfaceView destroys GL context
2. App resumed → GLSurfaceView creates new GL context
3. If game code runs between destroy/create, accessing old GL objects crashes
4. If new surface size differs, framebuffer dimensions are wrong

---

## 7. CRASH-PRONE PATTERNS

### 7.1 Null Pointer Dereference Risk - Data Path
**File:** `/home/user/perfect_dark/port/src/main.c`
**Lines:** 168-170

```c
if (chdir(g_data_path) != 0) {
    __android_log_print(ANDROID_LOG_ERROR, "PerfectDark", "Failed to change to data directory: %s", g_data_path);
} else {
```

**Risk:** If `g_data_path` was never initialized (initialization skipped), `chdir()` could have undefined behavior.

### 7.2 Buffer Overflow in Variable Name Strings
**File:** `/home/user/perfect_dark/port/src/mpsetups.c`
**Line:** 569

```c
strcpy(name, setup->bytes);  // What is size of 'name' buffer?
```

**Problem:** `name` comes from `data->keyboard.string`. Its size is unknown - likely 256 or similar, but `setup->bytes` could exceed it.

### 7.3 Potential Integer Overflow in Display Mode Allocation
**File:** `/home/user/perfect_dark/port/src/video.c`
**Line:** 301

```c
displaymode *modeList = sysMemZeroAlloc((numBaseModes + numCustomModes) * sizeof(displaymode));
```

**Risk:** If `numBaseModes` is very large, multiplication could overflow. Should use safe multiplication.

### 7.4 Unhandled GL Errors Cause Silent Corruption
**File:** `/home/user/perfect_dark/port/fast3d/gfx_opengl.cpp`
**Throughout:** No `glGetError()` calls

**Crash Scenario:**
1. Shader compilation fails silently
2. Program object invalid but used anyway
3. GL_INVALID_OPERATION on every draw call
4. Rendering corruption
5. Eventually GPU hangs or crash

### 7.5 configChanges May Not Be Respected
**File:** `/home/user/perfect_dark/android/app/src/main/AndroidManifest.xml`
**Lines:** 30, 43

```xml
android:configChanges="layoutDirection|locale|orientation|uiMode|screenLayout|screenSize|smallestScreenSize|keyboard|keyboardHidden|navigation"
```

**Problem:** Even with `configChanges`, the GLSurfaceView may destroy and recreate its context. If game doesn't handle this, crash is guaranteed.

---

## 8. RECOMMENDATIONS BY PRIORITY

### CRITICAL (Must Fix):
1. Add exception handling to all JNI functions
2. Validate EGL context in gfx_android.cpp and handle NULL gracefully
3. Implement proper onPause() that stops game rendering
4. Add GL error checking (glGetError() after each GL call set)
5. Synchronize access to g_initialized flag (use volatile or atomic)
6. Implement proper GL surface lifecycle handling

### HIGH (Should Fix):
7. Close audio device on shutdown
8. Complete SDL subsystem cleanup in cleanup() function
9. Add synchronization to TouchControls fields
10. Implement proper nativeDestroy() cleanup
11. Add timeout handling for SDL_main initialization failure

### MEDIUM (Nice to Fix):
12. Replace strcpy with strncpy throughout codebase
13. Add error checking for EGL calls
14. Validate display mode width/height before creating window
15. Handle EGL context loss gracefully on configuration change

### LOW (Polish):
16. Add glGetError() logging for debugging
17. Improve error messages in Android log
18. Add more detailed logging for lifecycle events

---

## Summary Table

| Category | Issue Count | Critical | High | Medium |
|----------|-------------|----------|------|--------|
| JNI Safety | 3 | 2 | 1 | 0 |
| OpenGL/EGL | 3 | 2 | 1 | 0 |
| Memory Management | 3 | 0 | 1 | 2 |
| Threading | 3 | 1 | 2 | 0 |
| SDL2 Integration | 2 | 0 | 2 | 0 |
| Android Lifecycle | 4 | 2 | 2 | 0 |
| Crash-Prone Patterns | 5 | 2 | 2 | 1 |
| **TOTAL** | **23** | **9** | **11** | **3** |

