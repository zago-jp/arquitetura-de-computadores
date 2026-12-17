CC = riscv64-unknown-elf-gcc
OBJCOPY = riscv64-unknown-elf-objcopy
CFLAGS = -march=rv32i -mabi=ilp32 -ffreestanding
OUT = build

.PHONY: all hex clean compare
all: hex
hex: $(OUT)/jogo.hex

$(OUT)/%.o: %.s
	mkdir -p $(OUT)
	$(CC) $(CFLAGS) -c -o $@ $<

$(OUT)/jogo.elf: $(OUT)/startup.o $(OUT)/jogo.o emulsiv.ld
	$(CC) $(CFLAGS) -nostdlib -T emulsiv.ld -o $@ $(filter %.o,$^)

$(OUT)/jogo.hex: $(OUT)/jogo.elf
	$(OBJCOPY) -O ihex $< $@

compare: hex
	$(OBJCOPY) -I ihex -O binary jogo.hex $(OUT)/original.bin
	$(OBJCOPY) -I ihex -O binary $(OUT)/jogo.hex $(OUT)/atual.bin
	@if cmp -s $(OUT)/original.bin $(OUT)/atual.bin; then echo HEX_IGUAL; else echo HEX_DIFERENTE; fi

clean:
	rm -f $(OUT)/startup.o $(OUT)/jogo.o $(OUT)/jogo.elf $(OUT)/jogo.hex $(OUT)/original.bin $(OUT)/atual.bin
