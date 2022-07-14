[{TableOfContents }]

# Example
## break
* break iter.c:6 if i == 5

### commands
* Suppose that I have a function format that is called by a lot of other functions. I want to break on it, but only after function do_step_3 has been called.
```
break do_step_3
commands
  break format
  continue
end
```
You could use this for your problem with something like:
```
break func
commands
  watch var
  continue
end
```

### watch
* watch only breaks on write, rwatch let you break on read, and awatch let you break on read/write.
```
   rwatch *0xfeedface
```
 
# Overview

### gdb commands
* list <line-number>,  list <line1, line2>
* run <arg1 arg2 ...>
* attach pid
### 断点调试
* break <line-number>
* break <function-name>
* break <line-number> if <conditional expression>
* info break
* delete breakpoint <point-number>
* enable breakpoint <point-number>
* disable breakpoint <point-number>
* clear, clear <number>
* watch <condition>
### 查看运行时数据
* print <variable-name>
* print <file::variable-name>
* print <function::variable-name>
* print func(arg1, arg2,...)
* print <expression>
* print <array-name>
### format
* x
** Regard the bits of the value as an integer, and print the integer in hexadecimal.
* d
** Print as integer in signed decimal.
* u
** Print as integer in unsigned decimal.
* o
** Print as integer in octal.
* t
** Print as integer in binary. The letter `t' stands for "two". (2)
* a
** Print as an address, both absolute in hexadecimal and as an offset from the nearest preceding symbol. 
** You can use this format used to discover where (in what function) an unknown address is located:
 	
```
(gdb) p/a 0x54320
$3 = 0x54320 <_initialize_vx+396>

The command info symbol 0x54320 yields similar results. See section info symbol.
```
* c
** Regard as an integer and print it as a character constant.
* f
** Regard the bits of the value as a floating point number and print using typical floating point syntax.

### 查看堆栈
* bt
* thread apply all bt
* 切换线程
** thread THREADNUMBER
### 查看信息
* info stack
* info frame
* info threads
* info args   打印出当前函数的参数名及其值。
* info locals 打印出当前函数中所有局部变量及其值。
* info catch  打印出当前的函数中的异常处理信息。

### IA32
```

	Summary of GDB commands for IA32 Systems

  Command                  Effect

Starting:
  gdb
  gdb <file>

Running and stopping

  quit                      Exit gdb
  run                       Run program
  run 1 2 3                 Run program with command-line arguments 1 2 3
  kill			    Stop the program
  quit			    Exit gdb
  Ctrl-d		    Exit gdb
  	Note: Ctrl-C does not exit from gdb, but halts the current
  	gdb command

Breakpoints

  break sum                 Set breakpoint at the entry to function sum
  break *0x40046b	    Set breakpoint at address 0x40046b
  disable 1		    Disable the breakpoint 1
			       (gdb numbers each breakpoint you create)
  enable 1		    Enable breakpoint 1
  delete 1                  Delete breakpoint 1
  delete                    Delete all breakpoints
  clear sum		    Clear any breakpoints at the entry to function sum


Execution

  stepi                     Execute one instruction
  stepi 4                   Execute four instructions
  nexti                     Like stepi, but proceed
			    through function calls without stopping
  step                      Execute one C statement
  continue                  Resume execution until the next breakpoint
  until 3                   Continue executing until program hits breakpoint 3
  finish                    Resume execution until current function returns
  call sum(1, 2)            Call sum(1,2) and print return value

Examining code

  disas                     Disassemble current function
  disas sum                 Disassemble function sum
  disas 0x8048335           Disassemble function around 0x8048335
  disas 0x8048335 0x8048343 Disassemble code within specified address range

  print /x $eip             Print program counter in hex
  print /d $eip             Print program counter in decimal
  print /t $eip             Print program counter in binary


Examining data

  print /d $eax             Print contents of %eax in decimal
  print /x $eax             Print contents of %eax in hex
  print /t $eax             Print contents of %eax in binary
  print 0x100               Print decimal representation of 0x100
  print /x 555              Print hex representation of 555
  print /x ($esp+8)         Print (contents of %esp) + 8 in hex
  print *(int *) 0xffffcca8 Print integer at address 0xffffcca8
  print *(int *) ($esp+8)   Print integer at address %esp + 8
  print (char *) 0xbfff890  Examine a string stored at 0xffffcca8

  x/w   0xffffcca8          Examine (4-byte) word starting at address
			    0xffffcca8
  x/w   $esp                Examine (4-byte) word starting at address in $esp
  x/wd  $esp                Examine (4-byte) word starting at address in $esp.
			    Print in decimal
  x/2w  $esp                Examine two (4-byte) words starting at address
			    in $esp
  x/2wd $esp                Examine two (4-byte) words starting at address
			    in $esp. Print in decimal
  x/g   $esp                Examine (8-byte) word starting at address in $esp.
  x/gd  $esp                Examine (8-byte) word starting at address in $esp.
			    Print in decimal
  x/a   $esp                Examine address in $esp. Print as offset from
			    previous global symbol.
  x/s   0xffffcca8          Examine a string stored at 0xffffcca8
  x/20b sum                 Examine first 20 opcode bytes of function sum
  x/10i sum                 Examine first 10 instructions of function sum

  (Note: the format string for the `x' command has the general form 
     x/[NUM][SIZE][FORMAT] where
 
    NUM  = number of objects to display
    SIZE = size of each object (b=byte, h=half-word, w=word,
	                        g=giant (quad-word))
    FORMAT = how to display each object (d=decimal, x=hex, o=octal, etc.)

    If you don't specify SIZE or FORMAT, either a default value, or the last
    value you specified in a previous `print' or `x' command is used.
  )

Useful information

  backtrace		    Print the current address and stack backtrace
  where			    Print the current address and stack backtrace

  info program		    Print current status of the program)
  info functions	    Print functions in program
  info stack		    Print backtrace of the stack)
  info frame		    Print information about the current stack frame
  info registers	    Print registers and their contents
  info breakpoints	    Print status of user-settable breakpoints

  display /FMT EXPR         Print expression EXPR using format FMT
			    every time GDB stops
  undisplay                 Turn off display mode
  help                      Get information about gdb

```

### X86-64
```

	Summary of GDB commands for x86-64 Systems

  Command                  Effect

Starting:
  gdb
  gdb <file>

Running and stopping

  quit                      Exit gdb
  run                       Run program
  run 1 2 3                 Run program with command-line arguments 1 2 3
  kill			    Stop the program
  quit			    Exit gdb
  Ctrl-d		    Exit gdb
  	Note: Ctrl-C does not exit from gdb, but halts the current
  	gdb command


Breakpoints

  break sum                 Set breakpoint at the entry to function sum
  break *0x80483c3          Set breakpoint at address 0x80483c3
  delete 1                  Delete breakpoint 1
  disable 1		    Disable the breakpoint 1
			       (gdb numbers each breakpoint you create)
  enable 1		    Enable breakpoint 1
  delete                    Delete all breakpoints
  clear sum		    Clear any breakpoints at the entry to function sum

Execution

  stepi                     Execute one instruction
  stepi 4                   Execute four instructions
  nexti                     Like stepi, but proceed
			    through function calls without stopping
  step                      Execute one C statement
  continue                  Resume execution until the next breakpoint
  until 3                   Continue executing until program hits breakpoint 3
  finish                    Resume execution until current function returns
  call sum(1, 2)            Call sum(1,2) and print return value

Examining code

  disas                     Disassemble current function
  disas sum                 Disassemble function sum
  disas 0x80483b7           Disassemble function around 0x80483b7
  disas 0x80483b7 0x80483c7 Disassemble code within specified address range

  print /x $rip             Print program counter in hex
  print /d $rip             Print program counter in decimal
  print /t $rip             Print program counter in binary

Examining data

  print /d $rax             Print contents of %rax in decimal
  print /x $rax             Print contents of %rax in hex
  print /t $rax             Print contents of %rax in binary
  print /d (int)$rax        Print contents of %rax in decimal after
			    sign-extending lower 32-bits.

                            You need this to print 32-bit, negative
                            numbers stored in the lower 32 bits of
                            %rax. For example, if the lower 32-bits of
                            %rax store 0xffffffff, you will see 

			    (gdb) print $rax
			    $1 = 4294967295
			    (gdb) print (int)$rax
			    $2 = -1
			    (gdb)

			    
  print 0x100               Print decimal representation of 0x100
  print /x 555              Print hex representation of 555
  print /x ($rsp+8)         Print (contents of %rsp) + 8 in hex
  print *(int *) 0xbffff890 Print integer at address 0xbffff890
  print *(int *) ($rsp+8)   Print integer at address %rsp + 8
  print (char *) 0xbfff890  Examine a string stored at 0xbffff890

  x/w   0xbffff890          Examine (4-byte) word starting at address
			    0xbffff890
  x/w   $rsp                Examine (4-byte) word starting at address in $rsp
  x/wd  $rsp                Examine (4-byte) word starting at address in $rsp.
			    Print in decimal
  x/2w  $rsp                Examine two (4-byte) words starting at address
			    in $rsp
  x/2wd $rsp                Examine two (4-byte) words starting at address
			    in $rsp. Print in decimal
  x/g   $rsp                Examine (8-byte) word starting at address in $rsp.
  x/gd  $rsp                Examine (8-byte) word starting at address in $rsp.
			    Print in decimal
  x/a   $rsp                Examine address in $rsp. Print as offset from
			    previous global symbol.
  x/s   0xbffff890          Examine a string stored at 0xbffff890
  x/20b sum                 Examine first 20 opcode bytes of function sum
  x/10i sum                 Examine first 10 instructions of function sum

  (Note: the format string for the `x' command has the general form 
     x/[NUM][SIZE][FORMAT] where
 
    NUM  = number of objects to display
    SIZE = size of each object (b=byte, h=half-word, w=word,
	                        g=giant (quad-word))
    FORMAT = how to display each object (d=decimal, x=hex, o=octal, etc.)

    If you don't specify SIZE or FORMAT, either a default value, or the last
    value you specified in a previous `print' or `x' command is used.
  )

Useful information

  backtrace		    Print the current address and stack backtrace
  where			    Print the current address and stack backtrace

  info program		    Print current status of the program)
  info functions	    Print functions in program
  info stack		    Print backtrace of the stack)
  info frame		    Print information about the current stack frame
  info registers	    Print registers and their contents
  info breakpoints	    Print status of user-settable breakpoints

  display /FMT EXPR         Print expression EXPR using format FMT
			    every time GDB stops
  undisplay                 Turn off display mode
  help                      Get information about gdb

```
