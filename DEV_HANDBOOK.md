# VerdantOS Programmer's Handbook
**Heads-up:** Raw `.BIN` binaries **currently fail to run in practice** (even though the loader/CLI path exists). If you actually want to add a new app or feature to VerdantOS right now, you have to add it directly in `processes.c` instead of shipping a standalone `.BIN`. YOU CAN add GUI programs but not CLI for some reason

## Hi! Meet the basics.
If you are reading this "handbook", you probably tought on making VerdantOS Software, didn't you?
If yes, this book is for you. 

### Basic requirements
You can write in C? Forget about it. You'll need to know one of **these** assemblers:
- YASM, 
- NASM,
- or Flat Assembly (FASM)
AND EVEN if you know how to make binaries with one of them, there are NO:
- ELF Files, 
- PE Files, 
- Standarized Runtime,
- Etc. 
Programs on VerdantOS are PURE BINARY CODE that is loaded DIRECTLY into your RAM.

### The Position-Independent Code (PIC) Trap
Because your binary is loaded dynamically by the CLI from the FAT16 filesystem into an arbitrary RAM location, **absolute addresses for labels will break**.
If you reference a string like `msg: db "Hello", 0`, the assembler calculates its offset from the start of the file (e.g., `0x1A`), not its physical address in RAM.
### Solution:
### The get_eip trick.
To find out where your code actually landed in memory, use this standard position-independent bootstrap at the start of your program (idk why but some comments in the code is in polish, but I'm too lazy to translate them):
YASM/NASM:
```
[bits 32]

start:
    ; 1. Dynamically calculate the load offset in RAM
    call get_eip
get_eip:
    pop ecx                 ; ECX = current address of 'get_eip' in RAM
    sub ecx, get_eip        ; ECX = base load offset difference
    
    ; 2. Adjust your string/data pointers using the base offset
    mov edx, ecx
    add edx, msg            ; EDX now holds the TRUE physical RAM address of 'msg'
    mov esi, edx            ; Ready to use!
    ```
    FASM:
    ```
    format binary
use32

start:
    ; 1. Dynamiczne obliczenie adresu bazowego w RAM-ie
    call get_eip
get_eip:
    pop ecx                 ; ECX = aktualny adres etykiety get_eip w pamięci
    sub ecx, get_eip        ; ECX = różnica (bazowy adres załadowania)
    
    ; 2. Przeliczenie wskaźnika do danych
    mov edx, ecx
    add edx, msg            ; EDX = prawdziwy fizyczny adres 'msg' w RAM-ie
    mov esi, edx            ; Przekazujemy do esi

    mov edi, 0xB8000        ; Adres bufora VGA

print_loop:
    mov al, [esi]
    test al, al
    jz hang
    mov ah, 0x0F            ; Biały tekst na czarnym tle
    mov [edi], ax
    inc esi
    add edi, 2
    jmp print_loop

hang:
    cli
    jmp $

msg: db 'FASM BINARIES WORK TOO!', 0
``` 
### VGA TEXT BUFFER
Since you don't have a standard output stream, you write directly to the hardware video memory located at 0xB8000.
- **Screen Layout**: 80x25
- **CELL FORMAT**:
Each Screen Cell is 2 Bytes.
Bit 1 is The ASCII Character, Bit 2 is Color Value (For example: `0x0F` is White text on black background)
- **MATH**: To move to the next character on the screen, increment your video pointer (EDI) by **2**.
### SCREEN CLEANING
YASM/NASM:
```
[bits 32]

clear_screen:
    mov edi, 0xB8000        ; Set EDI to the start of the VGA text mode buffer
    mov ecx, 2000           ; Number of cells on a standard 80x25 screen (80 * 25 = 2000)
    mov ax, 0x0720          ; AH = Attribute/Color (0x07 = light gray text on black background)
                            ; AL = ASCII code for space character (0x20)
    rep stosw               ; Fast string fill: copies AX to [EDI], decrements ECX, advances EDI by 2
    ret                     ; Return from procedure
```
FASM:
```
format binary
use32

clear_screen:
    mov edi, 0xB8000        ; Set EDI to the start of the VGA text mode buffer
    mov ecx, 2000           ; Number of cells on a standard 80x25 screen (80 * 25 = 2000)
    mov ax, 0x0720          ; AH = Attribute/Color (0x07 = light gray text on black background)
                            ; AL = ASCII code for space character (0x20)
    rep stosw               ; Fast string fill: copies AX to [EDI], decrements ECX, advances EDI by 2
    ret                     ; Return from procedure
```
### EXAMPLE VERDANTOS PROGRAM
```
[bits 32]

start:
    ; Position-independent base resolution
    call get_eip
get_eip:
    pop ecx
    sub ecx, get_eip
    
    mov edx, ecx
    add edx, msg            ; Fix string pointer
    mov esi, edx

    mov edi, 0xB8000        ; VGA text buffer base address

print_loop:
    mov al, [esi]           ; Load character
    test al, al             ; Check for null-terminator (0)
    jz hang
    
    mov ah, 0x0F            ; Attribute: White on Black
    mov [edi], ax           ; Write character + attribute to screen
    
    inc esi                 ; Next source character
    add edi, 2              ; Next screen cell (2 bytes per cell)
    jmp print_loop

hang:
    cli
    jmp $                   ; Infinite loop (prevents CLI from overwriting screen)

msg: db 'VERDANTOS YASM BINARY ACTIVE!', 0
```

### Warning!
If you want to make your program EXITABLE (via Shift+Esc, this will be avaiable by 1.1.1), DO NOT use `cli` in it's code.
### Compiling and Running
MAKE SURE THAT YOU HAVE ALREADY DONE `make setfs` BECAUSE YOU'LL NEED A HDA
You need to compile your program to a RAW binary
`yasm -f bin test.asm -o test.bin`
### Current Reality: `.BIN` Execution Is Broken
Right now, physically running `.BIN` binaries doesn't work as intended — don't waste hours debugging your ASM if your binary won't launch. 

Until binary execution is fixed:
- **To add a real program/window/app:** edit `processes.c` directly (register it in the menu/process list and implement its draw/input logic there).
- Treat the ASM examples below as a preview / reference for how raw 32-bit PIC binaries are structured once loading works properly.

And then, move it to the disk
`mcopy -i dysk.img <your_file> ::/<path>/<program_name>.BIN`

Then, simply run Your binary in the VerdantOS CLI. For Example `TEXTEDIT.BIN` 

## Adding a Program Directly in `processes.c`

Because `.BIN` execution currently does not work, the real way to add a new app or window to VerdantOS is to wire it straight into `processes.c`:

1. **Add state (if needed):** If your program needs its own state (counters, text buffers, flags, game board), define a `typedef struct` and a static array indexed by process ID (`[MAX_PROCESSES]`), then zero/reset it in `init_processes()` and initialize it in `create_process()`.
2. **Add a matcher helper:** Write a small `is_<name>_proc(const WindowProcess* p)` helper (matching by `p->name`) so input and drawing code can identify your window type.
3. **Add a menu entry:** In `handle_start_and_taskbar_click()`, check the click coordinates inside the Start menu (`mx >= 64 && mx <= 214`) and call `create_process("<name>", x, y, w, h)`. Then draw the matching `"> <name>"` label in `draw_all_processes()` where `start_menu_open` is handled.
4. **Handle clicks and keys:**
   - For mouse clicks inside the client area, add a branch in `update_processes()` (inside the `if (clicked_now && !title_bar_clicked ...)` block).
   - For keyboard input, add a branch in `process_send_key(char c)` checking `focused_process_id`.
5. **Draw the window:** In `draw_all_processes()`, inside the `for (int i = 0; i < process_count; i++)` loop, add an `else if (is_<name>_proc(p))` branch to render your UI using `gui_draw_rect()` and `gui_draw_string()`.
### WARNING!!
If you modify processes.c you must run `make clean && make setfs && make run` instead of `make run` to run this in QEMU. You WILL loose data on your hda.
## Questions you might ask
When Binaries for GUI?

Version 1.2.0 i guess

When LibC?

I don't know

## GOODBYE!
