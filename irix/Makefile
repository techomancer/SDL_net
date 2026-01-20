#!smake
# Universal IRIX smake Skeleton
# -----------------------------

# Toolchain Definitions (Adjust for MIPSpro or GCC)
# For IRIX MIPSpro, CC is usually 'cc', CXX is 'CC'
CC       = cc
CXX      = CC
LD       = cc
AR       = ar

# Configuration
DEBUG    = 0

# Global Flags
# -I.: Include current directory
CPPFLAGS = -I. -I../../SDL/include -I../include
CPPFLAGS += -DWORDS_BIGENDIAN=1

ABI_FLAGS = -mips3 -n32

#if $(DEBUG) == "1"
    OPT_FLAGS = -g -DDEBUG -D_DEBUG
#else
    OPT_FLAGS = -O2 -DNDEBUG
#endif

CFLAGS   = $(ABI_FLAGS) $(OPT_FLAGS) -c99
CXXFLAGS = $(ABI_FLAGS) $(OPT_FLAGS)
LDFLAGS  = $(ABI_FLAGS)
LIBS     = -lm

# --- User Customization Section ---

# Define per-directory flags here (format: DIR_NAME_FLAGS, replace ./- with _)
# Example: core_CFLAGS = -DDEBUG_CORE
# core_CFLAGS = 

# Define per-target flags here
# Example: myapp_LDFLAGS = -L/usr/local/lib
# myapp_LDFLAGS = 

# ----------------------------------

# Default target must be first
default: all

# Include the generated object definitions and rules
include objs.mk

# Main Targets
all: $(ALL_TARGETS)

clean:
	rm -f $(ALL_TARGETS) $(ALL_CLEAN_OBJS)
	rm -rf objs

# Force regeneration if project.def changes
objs.mk: project.def gen.sh
	./gen.sh

.PHONY: all clean default
