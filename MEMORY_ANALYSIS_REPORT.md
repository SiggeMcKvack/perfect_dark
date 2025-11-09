# Memory Management Analysis - Perfect Dark Android Port

## EXECUTIVE SUMMARY
The Perfect Dark Android port contains multiple memory management vulnerabilities across several categories. This analysis identifies 8 critical and high-severity issues that could lead to buffer overflows, use-after-free, and potential crashes on Android devices.

---

## 1. STRING OPERATIONS - BUFFER OVERFLOW RISKS

### CRITICAL ISSUES

#### 1.1 STRCPY Without Bounds Checking (Multiple Locations)

**File**: `/home/user/perfect_dark/port/src/main.c` - Line 180
```c
strcpy(g_data_path, "/data/data/com.perfectdark.port/files");
```
**Issue**: `strcpy()` with fixed-size buffer (512 bytes declared at line 106). While the source string is fixed length (43 bytes), this is a dangerous pattern that could be exploited.
**Severity**: MEDIUM - The hardcoded path is safe, but violates secure coding practices.
**Fix**: Use `strncpy()` instead.

**File**: `/home/user/perfect_dark/port/src/fs.c` - Line 104
```c
strcpy(homeDir, exeDir);
```
**Issue**: `strcpy()` copying `exeDir` (FS_MAXPATH+1 = 4097 bytes) into `homeDir` (FS_MAXPATH+1). No bounds checking.
**Severity**: MEDIUM - Potential for overflow if exeDir is corrupted.
**Fix**: Use `strncpy(homeDir, exeDir, FS_MAXPATH)`.

#### 1.2 STRCPY Without Bounds in Input Module (Critical)

**File**: `/home/user/perfect_dark/port/src/input.c` - Multiple lines
- Line 584: `strcpy(vkNames[key], vkPunctNames[key - SDL_SCANCODE_MINUS]);`
- Line 592-598: Multiple `strcpy()` calls copying to `vkNames[SDL_SCANCODE_*]`
- Line 602: `strcpy(vkNames[key], tmp);` where tmp is local `char tmp[8]`
- Line 611: `strcpy(vkNames[vk], vkMouseNames[vk - VK_MOUSE_BEGIN]);`
- Line 618: `strcpy(vkNames[vk], vkJoyNames[jbtn]);`
- Line 640: `strcpy(bindstr, "NONE");`

**Declaration**: Line 189
```c
static char vkNames[VK_TOTAL_COUNT][64];
```

**Issue**: While destination has 64 bytes, source strings from `vkPunctNames`, `vkMouseNames`, `vkJoyNames` arrays could overflow if incorrectly indexed. Array bounds not checked before copy.
**Severity**: HIGH - Potential buffer overflow if array indices are incorrect.
**Example**: If `jbtn` exceeds array bounds of `vkJoyNames`, strcpy will copy from out-of-bounds memory.

#### 1.3 SPRINTF Without Bounds (Multiple Locations)

**File**: `/home/user/perfect_dark/port/src/optionsmenu.c` - Lines 182, 207, 230, 252, 274
```c
sprintf(data->slider.label, "%.2f", (f32)data->slider.value / 100.f);
```
**Issue**: No bounds checking. Buffer size unknown (from union member).
**Severity**: MEDIUM - Depends on union member size.

**File**: `/home/user/perfect_dark/port/src/optionsmenu.c` - Line 782
```c
sprintf(data->slider.label, "%d FPS", data->slider.value);
```
**Issue**: Same as above.

#### 1.4 Strcpy in MultiPlayer Setup (Medium)

**File**: `/home/user/perfect_dark/port/src/mpsetups.c` - Lines 569, 572, 575
```c
strcpy(name, setup->bytes);           // Line 569
strcpy(g_MpSetup.name, name);         // Line 572
strcpy(setup->bytes, name);           // Line 575
```
**Issue**: No bounds checking. Source and destination sizes unknown.
**Severity**: MEDIUM - Could cause buffer overflow if setup->bytes exceeds buffer size.

#### 1.5 Static Buffer Dangerous Patterns

**File**: `/home/user/perfect_dark/port/src/mpsetups.c` - Lines 729, 744, 774, 776, 813, 816
```c
strcpy(g_TitleImportExportDialog, "Import Settings\n");  // Line 729
strcpy(g_LabelSetDefault, "Set Default\n");              // Line 776
```
**Declaration**: Lines 50-51
```c
static char g_TitleImportExportDialog[20];
static char g_LabelSetDefault[20] = "Set Default\n";
```
**Issue**: `"Import Settings\n"` is 18 bytes + null terminator = 19 bytes, fits in 20-byte buffer by 1 byte! Very tight.
**Severity**: MEDIUM - Risk of off-by-one overflow if string lengths change.

---

## 2. MEMORY ALLOCATION/DEALLOCATION PATTERNS

### 2.1 g_MempHeap Allocation Without Cleanup

**File**: `/home/user/perfect_dark/port/src/main.c` - Lines 290-293
```c
g_MempHeapSize = g_OsMemSize;
g_MempHeap = sysMemZeroAlloc(g_MempHeapSize);
if (!g_MempHeap) {
    sysFatalError("Could not alloc %u bytes for memp heap.", g_MempHeapSize);
}
```
**Issue**: 
- `g_MempHeap` is allocated at startup but never freed
- Allocated size is `g_OsMemSize` which can be up to 2048 MB (line 327 shows max configurable as 2048)
- No cleanup in the `cleanup()` function (line 94-101)
- On Android, this could be problematic if the activity is paused/resumed

**Severity**: HIGH - Permanent memory leak on app lifecycle events
**Impact**: Multiple app restarts could exhaust device memory

### 2.2 SDL Resource Management Issues

**File**: `/home/user/perfect_dark/port/src/system.c` - Lines 263, 311
```c
SDL_free(sdlPath);  // Lines 263, 311
```
**Issue**: `SDL_GetBasePath()` and `SDL_GetPrefPath()` return malloc'd memory that MUST be freed. This is done correctly in `sysGetExecutablePath()` and `sysGetHomePath()`.

**However**: In `sysGetHomePath()` for Android (lines 269-284), if the returned path is modified (strrchr/strcmp logic), the original sdlPath buffer is still freed at line 311. This is actually safe.

**Severity**: LOW (Actually handled correctly)

### 2.3 JNI String Handle Management

**File**: `/home/user/perfect_dark/port/src/main.c` - Lines 118-120
```c
const char* path = (*env)->GetStringUTFChars(env, dataPath, NULL);
strncpy(g_data_path, path, sizeof(g_data_path) - 1);
(*env)->ReleaseStringUTFChars(env, dataPath, path);
```
**Issue**: 
- JNI `GetStringUTFChars()` is correctly matched with `ReleaseStringUTFChars()` ✓
- However, if `strncpy` fails or throws exception, the release happens after copy
- **Critical for Android**: No null terminator guarantee on the original jstring if not properly validated

**Severity**: MEDIUM - Proper JNI handling but could be more robust

### 2.4 ClipboardText Leak Risk

**File**: `/home/user/perfect_dark/port/src/input.c` - Lines 1481-1495
```c
const char *inputGetClipboard(void)
{
    if (!clipboardText) {
        char *text = SDL_GetClipboardText();
        if (text) {
            clipboardText = text;  // LEAK: text is never freed before reassignment
            // remove non-printable and multibyte chars
            for (; *text; ++text) {
                if ((u8)*text < 0x20 || (u8)*text >= 0x7F) {
                    *text = '?';
                }
            }
        }
    }
    return clipboardText;
}
```
**Issue**: If `inputGetClipboard()` is called multiple times, `clipboardText` is only freed in `inputClearClipboard()` (line 1476). If clipboard changes between calls, old memory is not freed.

**Cleanup Function** (Lines 1473-1478):
```c
void inputClearClipboard(void)
{
    if (clipboardText) {
        SDL_free(clipboardText);
        clipboardText = NULL;
    }
}
```

**Severity**: MEDIUM - Potential memory leak if clipboard changes frequently

---

## 3. JNI LOCAL REFERENCES (Android-Specific)

### 3.1 Local Reference Management

**File**: `/home/user/perfect_dark/port/src/main.c` - Lines 110-127
```c
JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* reserved) {
    return JNI_VERSION_1_6;
}

JNIEXPORT void JNICALL
Java_com_perfectdark_port_MainActivity_nativeInit(JNIEnv* env, jobject thiz, jstring dataPath) {
    if (g_initialized) return;
    
    const char* path = (*env)->GetStringUTFChars(env, dataPath, NULL);
    strncpy(g_data_path, path, sizeof(g_data_path) - 1);
    (*env)->ReleaseStringUTFChars(env, dataPath, path);
    
    g_initialized = 1;
```

**Issue**: 
- The `dataPath` jstring reference is obtained from the caller and is NOT a local reference created in this function
- `ReleaseStringUTFChars` correctly releases the UTF chars but NOT the jstring itself
- This is actually correct behavior (jstring is managed by caller)
- However, no DeleteLocalRef calls for any actual local references created

**Severity**: LOW - JNI handling is correct for this use case

### 3.2 SDL_main() Function Integration Issues

**File**: `/home/user/perfect_dark/port/src/main.c` - Lines 148-175
```c
int SDL_main(int argc, char* argv[]) {
    // ...wait for initialization...
    int timeout = 50; // 5 seconds
    while (!g_initialized && timeout > 0) {
        SDL_Delay(100);
        timeout--;
    }
    
    if (!g_initialized) {
        __android_log_print(ANDROID_LOG_ERROR, "PerfectDark", "Android not initialized after timeout");
        return -1;
    }
```

**Issue**: Race condition - `g_initialized` is set in a separate JNI call. If initialization fails, the app continues but the main loop expects valid data path.

**Severity**: MEDIUM - Race condition could cause undefined behavior

---

## 4. FILE HANDLE MANAGEMENT

### 4.1 File Operations with Proper Cleanup

**File**: `/home/user/perfect_dark/port/src/fs.c` - Lines 202-226
```c
FILE *f = fopen(fullName, "rb");
if (!f) {
    return -1;
}
// ... processing ...
fclose(f);  // ✓ Properly closed
```

**File**: `/home/user/perfect_dark/port/src/system.c` - Lines 73-82
```c
FILE *f = fopen(logPath, "wb");
if (f) {
    fclose(f);  // ✓ Properly closed
}
```

**Assessment**: File operations are generally well-managed.

**Severity**: LOW - File handling is correct

### 4.2 Crash Log File

**File**: `/home/user/perfect_dark/port/src/crash.c` - Lines 145-149
```c
FILE *f = fopen(CRASH_LOG_FNAME, "wb");
if (f) {
    fprintf(f, "Crash!\n\n%s", msg);
    fclose(f);
}
```

**Issue**: In crash handler - file is opened with relative path. On Android, this might not work as expected.

**Severity**: LOW - Not critical since it's in crash handler

---

## 5. OPENGL RESOURCE MANAGEMENT

### 5.1 No glDeleteBuffers/glDeleteTextures Found

**File**: `/home/user/perfect_dark/port/fast3d/glad/glad.c` - Lines 65, 76
```c
exts_i = (char **)malloc((size_t)num_exts_i * (sizeof *exts_i));
// ...
char *local_str = (char*)malloc((len+1) * sizeof(char));
```

**Issue**: GLAD loader allocates memory for extensions parsing but unclear if it's freed. However, GLAD is initialization code, so leaks here happen once at startup.

**Severity**: LOW - One-time initialization leak, not per-frame

### 5.2 Video API Abstraction

**File**: `/home/user/perfect_dark/port/src/video.c` - Lines 72-124
Video system uses abstraction through `wmAPI` and `renderingAPI` structures. Actual GL resource cleanup logic is abstracted away.

**Severity**: Cannot fully assess - implementation in fast3d/ is complex

---

## 6. STATIC/GLOBAL BUFFERS WITH BOUNDS CONCERNS

### 6.1 Path Buffers (Generally Safe)

**File**: `/home/user/perfect_dark/port/src/fs.c` - Lines 20-24
```c
static char baseDir[FS_MAXPATH + 1];     // FS_MAXPATH typically 4096
static char modDir[FS_MAXPATH + 1];
static char saveDir[FS_MAXPATH + 1];
static char homeDir[FS_MAXPATH + 1];
static char exeDir[FS_MAXPATH + 1];
```

**Issue**: Multiple `strncpy()` operations write to these:
- Line 127: `strncpy(baseDir, fsFullPath(path), FS_MAXPATH);`
- Line 136: `strncpy(modDir, fsFullPath(path), FS_MAXPATH);`

**Assessment**: Using `strncpy()` with proper size limit. ✓ Safe

### 6.2 vkNames Array Bounds

**File**: `/home/user/perfect_dark/port/src/input.c` - Line 189
```c
static char vkNames[VK_TOTAL_COUNT][64];
```

**Calculation**: 
```
VK_TOTAL_COUNT = VK_JOY_BEGIN + INPUT_MAX_CONTROLLERS * INPUT_MAX_CONTROLLER_BUTTONS
                = (512 + 7) + 4 * 32
                = 519 + 128
                = 647
```

**Memory**: `647 * 64 = 41,408 bytes` (41 KB) on stack/data segment

**Issue**: While array is large enough for destination, source string lengths are not validated.
- `vkPunctNames` has 12 elements
- `vkMouseNames` has 7 elements  
- `vkJoyNames` has 31 elements

**Critical Loop** (Lines 615-620):
```c
for (u32 vk = VK_JOY1_BEGIN; vk < VK_TOTAL_COUNT; ++vk) {
    const u32 jidx = (vk - VK_JOY1_BEGIN) / INPUT_MAX_CONTROLLER_BUTTONS;
    const u32 jbtn = (vk - VK_JOY1_BEGIN) % INPUT_MAX_CONTROLLER_BUTTONS;
    strcpy(vkNames[vk], vkJoyNames[jbtn]);  // vkJoyNames has only 31 elements!
    vkNames[vk][3] = '1' + jidx;
}
```

**CRITICAL BUG**: `vkJoyNames` has 31 elements (indices 0-30), but `jbtn` can be 0-31 (32 values)!
- When `jbtn == 31`, accessing `vkJoyNames[31]` reads past array bounds (out-of-bounds read)
- This could copy garbage into `vkNames[vk]`

**Severity**: CRITICAL - Out-of-bounds array access

### 6.3 MultiPlayer Setup Names

**File**: `/home/user/perfect_dark/port/src/mpsetups.c` - Lines 50-51
```c
static char g_TitleImportExportDialog[20];
static char g_LabelSetDefault[20] = "Set Default\n";
```

**Strings Written**:
- "Import Settings\n" = 17 chars + null = 18 bytes ✓ Fits
- "Export Settings\n" = 17 chars + null = 18 bytes ✓ Fits
- "Set Default\n" = 12 chars + null = 13 bytes ✓ Fits
- "Clear Default\n" = 14 chars + null = 15 bytes ✓ Fits

**Severity**: LOW - Actually safe, but very tight margins

---

## 7. USE-AFTER-FREE PATTERNS

### 7.1 No Detected Use-After-Free

Comprehensive search shows:
- Memory allocated with `malloc()`/`calloc()` is wrapped in `sysMemAlloc()`/`sysMemZeroAlloc()`
- freed with `sysMemFree()` which calls `free()`
- No obvious double-free patterns detected
- No pointers used after `free()` detected in main flow

**Severity**: LOW - Use-after-free not detected

---

## 8. ANDROID-SPECIFIC ISSUES

### 8.1 Data Path Management

**File**: `/home/user/perfect_dark/port/src/main.c` - Lines 106, 177-184
```c
static char g_data_path[512] = {0};

const char* sysGetDataPath(void) {
    if (g_data_path[0] == '\0') {
        strcpy(g_data_path, "/data/data/com.perfectdark.port/files");  // STRCPY!
        sysLogPrintf(LOG_NOTE, "Using default Android data path: %s", g_data_path);
    }
    return g_data_path;
}
```

**Issue**: 
1. Uses `strcpy()` instead of `strncpy()`
2. Hardcoded path could be wrong on different installations
3. Falls back to hardcoded path if JNI initialization fails

**Severity**: MEDIUM - Works but dangerous pattern

### 8.2 Race Condition in Initialization

**File**: `/home/user/perfect_dark/port/src/main.c` - Lines 115-127, 148-175
```c
static int g_initialized = 0;

// Called from JNI
nativeInit() {
    // ... GetStringUTFChars, copy path ...
    g_initialized = 1;  // Signal that we're ready
}

// Called by SDL2
int SDL_main(int argc, char* argv[]) {
    int timeout = 50;
    while (!g_initialized && timeout > 0) {
        SDL_Delay(100);
        timeout--;  // 5 second timeout
    }
```

**Issue**: Race condition between two threads
- JNI runs on Android thread
- SDL_main runs on SDL thread
- No synchronization primitive (mutex/semaphore)
- If initialization takes > 5 seconds, SDL_main proceeds without valid data

**Severity**: MEDIUM - Race condition could cause crash

### 8.3 Activity Lifecycle Issues

**File**: `/home/user/perfect_dark/android/app/src/main/java/com/perfectdark/port/MainActivity.java` - Lines 97-100
```java
@Override
protected void onDestroy() {
    super.onDestroy();
    nativeDestroy();
}
```

**Issue**: 
- `nativeDestroy()` doesn't free `g_MempHeap`
- Activity paused/resumed could leak memory
- No cleanup of SDL resources in onPause/onDestroy

**Severity**: MEDIUM - Memory not cleaned up on activity lifecycle

---

## SUMMARY TABLE

| # | Issue | File | Line | Severity | Type |
|---|-------|------|------|----------|------|
| 1 | strcpy without bounds | main.c | 180 | MEDIUM | Buffer Overflow |
| 2 | strcpy without bounds | fs.c | 104 | MEDIUM | Buffer Overflow |
| 3 | strcpy in input module | input.c | 584, 592-618, 640 | HIGH | Buffer Overflow |
| 4 | sprintf without bounds | optionsmenu.c | 182, 207, 230, 252, 274, 782 | MEDIUM | Buffer Overflow |
| 5 | strcpy in mpsetups | mpsetups.c | 569, 572, 575 | MEDIUM | Buffer Overflow |
| 6 | Static buffer strcpy | mpsetups.c | 729, 744, 776 | MEDIUM | Buffer Overflow |
| 7 | g_MempHeap no cleanup | main.c | 290-293 | HIGH | Memory Leak |
| 8 | Clipboard memory leak | input.c | 1481-1495 | MEDIUM | Memory Leak |
| 9 | vkJoyNames out-of-bounds | input.c | 615-620 | CRITICAL | Array Bounds |
| 10 | JNI race condition | main.c | 115-175 | MEDIUM | Race Condition |
| 11 | g_initialized race | main.c | 148-175 | MEDIUM | Race Condition |
| 12 | Activity lifecycle | MainActivity.java | 97-100 | MEDIUM | Resource Leak |

---

## RECOMMENDATIONS

1. **Immediate**: Fix the vkJoyNames out-of-bounds access (line 615-620 in input.c)
2. **High Priority**: Add proper cleanup for g_MempHeap in cleanup() function
3. **High Priority**: Replace all strcpy() calls with strncpy() bounds-checked versions
4. **Medium Priority**: Add proper synchronization (mutex) for g_initialized flag
5. **Medium Priority**: Implement proper activity lifecycle cleanup in Java code
6. **Medium Priority**: Validate all sprintf() calls have proper buffer sizes
7. **Low Priority**: Fix GLAD loader potential memory leak (one-time at startup)

---

