CC = gcc

CFLAGS = -I../../include \
    -I../../lib/libttak/include \
    -Wall -Wextra -O2 \
    -std=c2x \
    -D_XOPEN_SOURCE_EXTENDED \
    -D_GNU_SOURCE

LDFLAGS = -lm

TARGET = percentile

all: $(TARGET)

$(TARGET): percentile.c ../../src/json/json.c
	$(CC) $(CFLAGS) $^ -o $@ $(LDFLAGS)

install: $(TARGET)
	@mkdir -p $(HOME)/.nsr/plugins
	@rm -f $(HOME)/.nsr/plugins/*.so
	cp $(TARGET) $(HOME)/.nsr/plugins/

clean:
	rm -f $(TARGET) *.so

.PHONY: all install clean
