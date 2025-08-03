# cl-allegro-nuklear/src/example.lisp にて slime-eval-buffer

nuklear 学習の手始めに　example.lisp を試してみましたが、以下のエラーで勧めませんでした。

```
Unknown CFFI type CL-LIBALLEGRO-NUKLEAR:EDIT-TYPES
   [Condition of type CFFI::UNDEFINED-FOREIGN-TYPE-ERROR]

Restarts:
 0: [RETRY] Retry SLIME interactive evaluation request.
 1: [*ABORT] Return to SLIME's top level.
 2: [ABORT] abort thread (#<THREAD tid=56408 "worker" RUNNING {100E2A8003}>)

Backtrace:
  0: (CFFI::UNDEFINED-FOREIGN-TYPE-ERROR CL-LIBALLEGRO-NUKLEAR:EDIT-TYPES :DEFAULT)
  1: (CFFI::PARSE-TYPE CL-LIBALLEGRO-NUKLEAR:EDIT-TYPES)
  2: (CFFI::ENSURE-PARSED-BASE-TYPE CL-LIBALLEGRO-NUKLEAR:EDIT-TYPES)
  3: (CFFI:FOREIGN-ENUM-VALUE CL-LIBALLEGRO-NUKLEAR:EDIT-TYPES :+EDIT-SIMPLE+ :ERRORP T)
  4: (CALCULATOR #.(SB-SYS:INT-SAP #X7D04D167B7B8))
  5: ((LAMBDA (ARGC ARGV)) #<unused argument> #<unused argument>)
  6: ((LAMBDA (SB-ALIEN::ARGS-POINTER SB-ALIEN::RESULT-POINTER FUNCTION)) #<unavailable argument> #<unavailable argument> #<unavailable argument>)
  7: ("foreign function: funcall_alien_callback")
  8: ("foreign function: callback_wrapper_trampoline")
  9: ("foreign function: #x50000D57")
 10: ("foreign function: #x1F8000000002")
 11: ((LAMBDA ()))
 12: (SB-INT:SIMPLE-EVAL-IN-LEXENV (FLOAT-FEATURES:WITH-FLOAT-TRAPS-MASKED (:DIVIDE-BY-ZERO :INVALID :INEXACT :OVERFLOW :UNDERFLOW) (CL-LIBALLEGRO:RUN-MAIN 0 (CFFI-SYS:NULL-POINTER) (CFFI:CALLBACK MAIN))) ..
 13: (EVAL (FLOAT-FEATURES:WITH-FLOAT-TRAPS-MASKED (:DIVIDE-BY-ZERO :INVALID :INEXACT :OVERFLOW :UNDERFLOW) (CL-LIBALLEGRO:RUN-MAIN 0 (CFFI-SYS:NULL-POINTER) (CFFI:CALLBACK MAIN))))
 --more--

```