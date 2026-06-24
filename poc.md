# Instance.new() 

## The RVAs

```
setCreator:              0x46D6E90
SetParent (inner):       0x463F910
Creator<T>::create:      0x2214530  (Highlight example, same pattern for other types)
getDescriptor:           0x2213C90
ClassDescriptor:         0x7D69490
Highlight factory ctor:  0x294EE40
Creator vftable:         0x5ED4B80  (create is [0])
```

tested on 8884371d30284041 - these don't change much between builds but verify anyway

## Highlight Layout

if u need to actually *use* the instance you make:

```
Adornee (+0xD0):           weak_ptr<Instance>
FillColor (+0xE0):         Color3
OutlineColor (+0xEC):      Color3
DepthMode (+0xF8):         enum
FillTransparency (+0xFC):  float
LineThickness (+0x100):    float
OutlineTransparency (+0x104): float
Enabled (+0x10C):          bool
```

just memset and write what u need

## The Call

```
Creator<T>::create(
  rcx = nullptr,
  rdx = &shared_ptr<Instance>* (points to 16 byte output buffer),
  r8 = DataModel* (nullptr = auto-fetch from TLS)
)
```

**important**: when r8 is nullptr, engine calls sub_48A1EA0 which is straight up INT3 trapped. like 16 INT3s. that's where byfron catches u.

## How To Actually Run It

### 



**step 1: module stomp**
- the dll i would reccomend is combase ive personally used it
- write ur shellcode there
- now your return address points to advapi32, not external memory

**step 2: thread hijack**
- find a roblox thread that's sleeping (waitforsingleobject, whatever)
- suspendthread, getthreadcontext
- patch rip to point at your stomp'd code
- resumethread
- shellcode runs as a legitimate roblox thread with real tls and stack

**step 3: return**
- either have shellcode jmp back to saved rip
- or call setthreadcontext again from external to restore

veh walker sees `[advapi32 frame] → [your stub in advapi32] → highlight::create` - all legit pe addresses. works.

### the long play: manual map a dll

if stomp + hijack fails:
- manual map a tiny dll (no loadlibrary notifications)
- hide it from peb
- run from its .text
- all the constraints disappear


## What ive tried that worked

```cpp

HANDLE hThread = OpenThread(THREAD_GET_CONTEXT | THREAD_SET_CONTEXT | THREAD_SUSPEND_RESUME, 0, tid);
SuspendThread(hThread);

CONTEXT ctx = {};
ctx.ContextFlags = CONTEXT_ALL;
GetThreadContext(hThread, &ctx);

ULONGLONG saved_rip = ctx.Rip;
ctx.Rip = (ULONGLONG)your_stomped_shellcode;
SetThreadContext(hThread, &ctx);
ResumeThread(hThread);

// let shellcode run, then either:
// - shellcode does: jmp saved_rip
// - or you call setthreadcontext again to restore
```

inside your shellcode:
- call creator<highlight>::create with valid shared_ptr output buffer
- if u wanna bypass the int3 trap at auto-fetch, pass a real datamodel* in r8
- OR just don't call that auto-fetch path at all (easier)

## One More Thing

VirtualAllocEx actually works for allocating the space you need some people claim its "hooked"

```
shellcode at: 0x232d9350000
data offset:  0xc8
size needed:  0x290
```

but the whole point is you're trying to *avoid* veh noticing foreign code. that's why stomp > allocex.

## tl;dr

1. write shellcode that calls creator<t>::create  
2. stomp it into an untrusted dll's .text tail  
3. find a parked roblox thread and hijack it  
4. jump to your code, let it run, return  

if that doesn't work, manual-map. if that doesn't work, you hit etw-ti and you're cooked (move internal).

don't overthink it. most people fail cuz they overthink.
