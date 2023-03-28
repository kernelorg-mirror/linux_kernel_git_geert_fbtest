
TOPDIR = ..

HOST_TARGET = pnmtohex

CFLAGS += $(shell pkg-config --exists netpbm && pkg-config --cflags netpbm)
CFLAGS += -I/usr/include/netpbm

# Modern distro's (e.g. Debian, Fedora Core) seem to have -lnetpbm only
#LIBS += -lnetpnm -lnetpbm -lnetpgm -lnetppm
LIBS += -lnetpbm
LIBS += $(shell pkg-config --exists netpbm && pkg-config --libs netpbm)

include $(TOPDIR)/Rules.make

