SDK_PREFIX?=arm-none-eabi-
CC=$(SDK_PREFIX)gcc
OBJCOPY=$(SDK_PREFIX)objcopy
GDB=gdb-multiarch
TARGET=firmware
CPU=cortex-m4

all: $(TARGET).bin

$(TARGET).elf: start.o lscript.ld
	$(CC) start.o -mcpu=$(CPU) -mthumb -Wall --specs=nosys.specs -nostdlib -lgcc \
	-Tlscript.ld -o $(TARGET).elf

start.o: start.S
	$(CC) -x assembler-with-cpp -c -O0 -g3 -mcpu=$(CPU) -mthumb -Wall start.S -o start.o

$(TARGET).bin: $(TARGET).elf
	$(OBJCOPY) -O binary -F elf32-littlearm $(TARGET).elf $(TARGET).bin

gdb: $(TARGET).elf
	$(GDB) $(TARGET).elf

clean:
	rm -f *.o *.elf *.bin