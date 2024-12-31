This is a quick example that reads the current date and time from the onboard Real-Time Clock.

This requires the [[Library|PCF8584-Interface-Library]] to be saved into a file named `pcf8584.asm`.

```asm
!addr {
    PUTHEX = $fb10
    CHROUT = $ffd2
}

DS1307_ADDRESS = $68
PCF_OWN_ADDRESS = $55

; BASIC launcher
* = $1001 ; 10 SYS 4109 ($100d)
!zone launcher {
    !word .nextline, 0      ; second word is line number
    !byte $9e               ; SYS
    !pet "4109"             ; Address (in string format)
    !byte 0                 ; End of instruction
.nextline:
    !byte 0, 0              ; End of BASIC program
}

* = 4109
    jmp start
    
;-----------------------------------------------------------------------------------------------------------------------
; INCLUDES
;-----------------------------------------------------------------------------------------------------------------------
!source "pcf8584.asm"

;-----------------------------------------------------------------------------------------------------------------------
; MAIN PROGRAM
;-----------------------------------------------------------------------------------------------------------------------
start:
    lda #PCF_OWN_ADDRESS
    jsr i2c_init

    ; Read - Step 1: Write starting register ($00)
    lda #$00
    sta pcfbuf
    lda #<pcfbuf
    sta PCF_BUF_PTR
    lda #>pcfbuf
    sta PCF_BUF_PTR + 1
    lda #1
    sta PCF_BUF_LEN
    lda #DS1307_ADDRESS
    jsr i2c_send

    ; Step 2: Read all registers (8)
    lda #8
    sta PCF_BUF_LEN
    lda #DS1307_ADDRESS
    jsr i2c_receive

    ; Print received date/time (Encoded in BCD)
    lda pcfbuf + 4      ; Day
    jsr PUTHEX
    lda #$2f            ; Slash
    jsr CHROUT
    lda pcfbuf + 5      ; Month
    jsr PUTHEX
    lda #$2f            ; Slash
    jsr CHROUT
    lda pcfbuf + 6      ; Year
    jsr PUTHEX

    lda #' '
    jsr CHROUT
    
    lda pcfbuf + 2      ; Hours
    and #$3f
    jsr PUTHEX
    lda #$3a            ; Colon
    jsr CHROUT
    lda pcfbuf + 1      ; Minutes
    jsr PUTHEX
    lda #$3a            ; Colon
    jsr CHROUT
    lda pcfbuf          ; Seconds
    and #$7f
    jsr PUTHEX  
    lda #13
    jsr CHROUT
    
    rts

;-----------------------------------------------------------------------------------------------------------------------
; DATA SECTION
;-----------------------------------------------------------------------------------------------------------------------
pcfbuf: !fill 16, 0
```