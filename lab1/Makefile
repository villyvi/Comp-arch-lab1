SDK_PREFIX?=arm-none-eabi-
CC = $(SDK_PREFIX)gcc
LD = $(SDK_PREFIX)ld
OBJCOPY = $(SDK_PREFIX)objcopy
QEMU = qemu-system-arm
BOARD ?= stm32vldiscovery      
MCU ?= cortex-m4
TARGET = firmware
CPU_CC = cortex-m4
TCP_ADDR = 1234

all: $(TARGET).bin

$(TARGET).bin: start.o
	$(CC) start.o -mcpu=$(CPU_CC) -mthumb -Wall --specs=nosys.specs -nostdlib -lgcc -T./lscript.ld -o $(TARGET).elf
	$(OBJCOPY) -O binary -F elf32-littlearm $(TARGET).elf $(TARGET).bin

start.o: start.S
	$(CC) -x assembler-with-cpp -c -O0 -g3 -mcpu=$(CPU_CC) -mthumb -Wall start.S -o start.o

clean:
	rm -f *.o *.elf *.bin

qemu:
	# run in text-only mode so GTK initialization isn't required
	$(QEMU) -M $(BOARD) -m 128M -nographic -kernel $(TARGET).bin -S -gdb tcp::$(TCP_ADDR)

gdb:
	gdb-multiarch $(TARGET).elf