The following code is a small "library" implementing functions to initialize the board, send and receive data to/from an I<sup>2</sup>C device.

Ideally the code should be put in a file named `pcf8584.asm` which can then be `!source`'d from the main assembly file.

```nesasm
!addr {
	PCF_BASE = $fe04
	
	PCF_S0 = PCF_BASE
	PCF_S1 = PCF_BASE + 1
	
	PCF_BUF_PTR = $fc			; +$fd
	PCF_BUF_LEN = $fe
}

; Control
PCF_S1_PIN = 1 << 7
PCF_S1_ENABLE_BUS = 1 << 6
PCF_S1_SEL_S0PRIME = 0
PCF_S1_SEL_S2 = 1 << 5
PCF_S1_SEL_S3 = 1 << 4
PCF_S1_ENABLE_INT = 1 << 3
PCF_S1_START = 1 << 2
PCF_S1_STOP = 1 << 1
PCF_S1_ACK = 1 << 0

; Status
PCF_ST_PIN = 1 << 7
PCF_ST_STOP_DETECTED = 1 << 5		; Slave receiver mode only
PCF_ST_BUS_ERROR = 1 << 4
PCF_ST_SLAVE_ACK = 1 << 3			; 0 when slave ack'ed
PCF_ST_ADDRESSED_AS_SLAVE = 1 << 2
PCF_ST_LOST_ARBITRATION = 1 << 1
PCF_ST_BUS_AVAILABLE = 1 << 0			

PCF_S2_BUSCLK_90_KHZ = 0
PCF_S2_BUSCLK_45_KHZ = 1 << 0
PCF_S2_BUSCLK_11_KHZ = 1 << 1
PCF_S2_BUSCLK_1_5_KHZ = (1 << 1) | (1 << 0)
PCF_S2_INTCLK_3_MHZ = 0
PCF_S2_INTCLK_4_43_MHZ = (1 << 4)
PCF_S2_INTCLK_6_MHZ = (1 << 4) | (1 << 2)
PCF_S2_INTCLK_8_MHZ = (1 << 4) | (1 << 3)
PCF_S2_INTCLK_12_MHZ = (1 << 4) | (1 << 3) | (1 << 2)

!zone pcf8584 {
;-----------------------------------------------------------------------------------------------------------------------
i2c_init:
;-----------------------------------------------------------------------------------------------------------------------
; Initialize the PCF8584 chip
; IN: A=Own address
; CLOB: A
;-----------------------------------------------------------------------------------------------------------------------
	; Set own address
	pha
	lda #(PCF_S1_PIN | PCF_S1_SEL_S0PRIME)
	sta PCF_S1
	pla
	sta PCF_S0
	
	; Configure clock
	lda #(PCF_S1_PIN | PCF_S1_SEL_S2)
	sta PCF_S1
	lda #(PCF_S2_BUSCLK_90_KHZ | PCF_S2_INTCLK_12_MHZ)
	sta PCF_S0
	
	; Enable serial output
	lda #(PCF_S1_PIN | PCF_S1_ENABLE_BUS | PCF_S1_ACK)
	sta PCF_S1
	
	rts
	
;-----------------------------------------------------------------------------------------------------------------------
i2c_send:
;-----------------------------------------------------------------------------------------------------------------------
; Send data to an i2c slave device
; IN: PCF_BUF_PTR=Pointer to buffer to be transferred, PCF_BUF_LEN=Transfer length, A=Slave address
; CLOB: A, Y
;-----------------------------------------------------------------------------------------------------------------------
	pha
	
	; Wait for bus to be free
	lda #PCF_ST_BUS_AVAILABLE
-	bit PCF_S1
	beq -
	; TODO: Timeout mechanism
	
	; Send slave address and start the transfer (i.e.: START condition is generated)
	pla
	asl						; LSB=0 => Write
	sta PCF_S0
	ldy #0					; We'll use Y to count tx'ed bytes, clear it now
	lda #(PCF_S1_PIN | PCF_S1_ENABLE_BUS | PCF_S1_START | PCF_S1_ACK)
	sta PCF_S1

	; Wait for transmission to complete
.wait_for_tx_complete:
	lda #PCF_ST_PIN
-	bit PCF_S1
	bne -
	; TODO: Timeout mechanism
	
	; Done, slave acknowleged?
	lda PCF_S1
	and #PCF_ST_SLAVE_ACK
	beq .send_next			; Note 0 when ack'ed!
	
	; Handle failure
	; TODO
	jmp .stop_send
	
.send_next:
	cpy PCF_BUF_LEN
	beq .stop_send
	lda (PCF_BUF_PTR), y
	sta PCF_S0
	iny
	jmp .wait_for_tx_complete
	
	; Receiver ack'ed byte
.stop_send:
	lda #(PCF_S1_PIN | PCF_S1_ENABLE_BUS | PCF_S1_STOP | PCF_S1_ACK)
	sta PCF_S1
	
	rts
	
;-----------------------------------------------------------------------------------------------------------------------
i2c_receive:
;-----------------------------------------------------------------------------------------------------------------------
; Send data to an i2c slave device
; IN: PCF_BUF_PTR=Pointer to buffer to store data into, PCF_BUF_LEN=Transfer length, A=Slave address
; CLOB: A, Y
;-----------------------------------------------------------------------------------------------------------------------
	; Send slave address
	sec
	rol						; LSB=1 => Read
	sta PCF_S0
	
	; Wait for bus to be free
	lda #PCF_ST_BUS_AVAILABLE
-	bit PCF_S1
	beq -
	; TODO: Timeout mechanism
	
	; Start the transfer (i.e.: START condition is generated)
	lda #(PCF_S1_PIN | PCF_S1_ENABLE_BUS | PCF_S1_START | PCF_S1_ACK)
	sta PCF_S1

	ldy #0					; We'll use X to count tx'ed bytes, clear it now
	dec PCF_BUF_LEN			; We'll need to jump before the last byte, so decrement this
	
.wait_for_rx:
	; Wait for byte to be fully received
	lda #PCF_ST_PIN
-	bit PCF_S1
	bne -
	; TODO: Timeout mechanism
	
	; Done, slave acknowleged?
	lda PCF_S1
	and #PCF_ST_SLAVE_ACK
	beq .recv_next			; Note 0 when ack'ed!
	
	; Handle failure
	; TODO
	jmp .stop_recv

.recv_next:
	cpy PCF_BUF_LEN								; Remember this was decremented
	beq .recv_last_byte

	; Retrieve received byte and store it
	lda PCF_S0
	cpy #0										; First byte is bogus, skip it
	beq +
	dey
	sta (PCF_BUF_PTR), y						; This starts storing at PCF_BUF_PTR when y=1
	iny
+	iny											; Next!
	jmp .wait_for_rx
	
.recv_last_byte:
	lda #(PCF_S1_ENABLE_BUS)			; Prepare NACK
	sta PCF_S1
	lda PCF_S0									; Read second-last byte and send NACK
	dey
	sta (PCF_BUF_PTR), y
	iny
	
	; Wait for transmission to complete
	lda #PCF_ST_PIN
-	bit PCF_S1
	bne -
	; TODO: Timeout mechanism
	
.stop_recv:
	; Send STOP condition
	lda #(PCF_S1_PIN | PCF_S1_ENABLE_BUS | PCF_S1_STOP | PCF_S1_ACK)
	sta PCF_S1
	
	; Read last byte from the PCF data buffer
	lda PCF_S0
	sta (PCF_BUF_PTR), y						; No need to dec/inc Y at this point
	
	rts
}
```