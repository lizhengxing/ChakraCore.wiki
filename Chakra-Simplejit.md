### What's simplejit?
Chakra has two-tier jit compiler. The Simple JIT Compiler is a less optimizing version of the Full JIT which generates highly optimized code.<br><br>
Currently, Chakra has 2 simplejit implementations. It's determined based on the NewSimpleJit flag:<br>
```
  - Off: Behave as old simple JIT (does full profiling)
  - On:  Behave as new simple JIT (does not profile, includes fast paths)
```
The default NewSimpleJit flag is: off. So we will focus on the old simplejit in this blog from now on.
### Why need simplejit?
Chakra's interpreter is pretty slow and its fulljit compilation is time consuming.<br>
For performance issue, The function execution needs the faster switchover from interpreter to JIT code and therefore deliver a faster startup for apps and sites.<br>
Simplejit can help it. Because In most cases, simple JIT compilation costs less time than full JIT compilation.

### When does simplejit kick in?
It's tricky for understanding when simplejit kicks in. It depends on the following 4 scenarios:
1. ENABLE_PROFILE_INFO (defined in lib\Common\CommonDefines.h)
```
   0: non-profiling interpreter ---> Fulljit
   1: Autoprofilinginterpreter0 ---> profilinginterpreter0 ---> AutoProfilingInterpreter1 --> SimpleJit --> ProfilingInterpreter1 --> FullJit

   default is: 1
``` 
2. WasCalledFromLoop
```
   If Chakra detects a function is called from loop, It will invoke SetFullJitThreshold() with skipSimpleJit as one parameter.
   Here skipSimpleJit = !CONFIG_FLAG(NewSimpleJit).  As Default NewSimpleJit is off, skipSimplejit will be true. 
   The simplejit stage will be skipped if a function is called from loop.

   But if EnforceExecutionModeLimits flag is set for Chakra execution, Chakra will not call SetFullJitThreshold() in this
   situation. That means Chakra will still go through the Simplejit stage even if a function is called from loop.
```
3. HasHotLoop
```
   If Chakra detects a loop is hot, It will invoke SetFullJitThreshold() with skipSimpleJit=true as one parameter.
   The simplejit stage will be skipped for a hot loop.
```
4. IsSpeculativeJitCandidate
```
   Before a function starts to run, Chakra will check whether it's a speculative jit candidate. 
   the result depends on ProfileBasedSpeculativeJit flag.

   on: 
   speculative jit candidate condition is:
   byteCodeSizeGenerated < (uint)CONFIG_FLAG(SpeculationCap) 
                                                             || 
   (byteCodeSizeGenerated < (uint)CONFIG_FLAG(ProfileBasedSpeculationCap) && 
    (loopPercentage >= 50 || straightLineSize < 300))

   off: 
   speculative jit candidate condition is:
   byteCodeSizeGenerated < (uint)CONFIG_FLAG(SpeculationCap)

   Default:
   ProfileBasedSpeculativeJit: true
   SpeculationCap:             1
   ProfileBasedSpeculationCap: 1600
   
   loopPercentage:     loop code size in a function's bytecode.
   straightLineSize :  (a function's bytecode size - loopPercentage)

   The speculative jit candidates will be tiered up to fulljit stage directly and skip the simplejit stage.
```
  <br>By default, If a function isn't WasCalledFromLoop, HasHotLoop and Speculative candidate, it will go through like:
```
  Autoprofilinginterpreter0 ---> profilinginterpreter0 ---> AutoProfilingInterpreter1 --> SimpleJit --> 
  ProfilingInterpreter1 --> FullJit

  Default:
  Autoprofilinginterpreter0 limit:  12
  profilinginterpreter0 limit:      4
  AutoProfilingInterpreter1 limit:  68
  SimpleJit limit:                  21
  ProfilingInterpreter1 limit:      0
```
### What simplejit does?
  Simplejit and Fulljit shares the same compilation pipeline.
  The main function for both simplejit and fulljit compilation is Func::TryCodegen() in lib\Backend\Func.cpp.

  The compilation pipeline is:
```
  Bytecode stream --> IR build --> inlining --> Flow graph build --> GlobOpt --> lower --> register allocation --> 
  peephole opt --> simple code layout --> Prolog/Epilog lower --> final lower --> emit machine code.
```
  The difference between simplejit and fulljit happens at "IR build" phase and "lower" phase.
```
  IR build: simplejit will convert all OP_Profiledxxx bytecodes into JitProfilingInstr type irs. This means Chakra still 
            does profiling work in jit. 

  Lower:    Every JitProfilingInstr type ir will be converted into a call instruction. the target of the call instruction
            is a c++ Helper function. 
            All helper functions are implemented in lib\Backend\SimpleJitProfilingHelpers.cpp and lib\Runtime\Language\ProfilingHelpers.cpp 

            The helper function implementation is almost same as the OP_Profiledxxx bytecode handler. They are sharing the same c++ code.
```
 <br>Although simplejit does less optimizations due to not use profiling information, It still goes through all the optimizing phases and does the time consumed register allocation. <br>
  The compilation time of simplejit might not as fast as we thought before.  
 
### What information does simplejit profiler collect?
  The information is same as what the profilinginterpreter collects.<br>
```
Field(DynamicProfileFunctionInfo *) dynamicProfileFunctionInfo; --> consist by the amounts of the following xxInfos
Field(CallSiteInfo *) callSiteInfo;                             -->record return type, Inline Cache Index, isArgConstant, isConstructorCall, dontInline, isPolymorphic 
Field(ValueType *) returnTypeInfo;                              -->record value type
Field(ValueType *) divideTypeInfo;                              -->record value type
Field(ValueType *) switchTypeInfo;                              -->record value type
Field(LdLenInfo *) ldLenInfo;                                   -->record array type 
Field(LdElemInfo *) ldElemInfo;                                 -->record array type, elem type and flags (inline cache type, value slot location)
Field(StElemInfo *) stElemInfo;                                 -->record array type, flags (inline cache type, value slot location)
Field(ArrayCallSiteInfo *) arrayCallSiteInfo;                   -->record array type when it's created.
Field(ValueType *) parameterInfo;                               -->record value type
Field(FldInfo *) fldInfo;                                       -->record value type and flags (inline cache type, value slot location)
Field(ValueType *) slotInfo;                                    -->record value type
Field(ImplicitCallFlags *) loopImplicitCallFlags;               -->record implicit call type in loop
Field(ImplicitCallFlags) implicitCallFlags;                     -->record implicit call type
Field(BVFixed*) loopFlags;                                      -->record loop count and isInterpreted, memopMinCountReached
Field(ThisInfo) thisInfo;                                       -->record this type and its value type.
     
defined in lib\Runtime\Language\DynamicProfileInfo.h
```
