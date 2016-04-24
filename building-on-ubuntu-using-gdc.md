This code builds easily on ubuntu (15.10 and 16.04) easily, with gdc, although it requires either a different Makefile or modification to the existing one.

1. Make sure you have the gdc compiler:
      sudo apt-get install gdc

2. Make sure you get the gtkd zip file, run 'make' on it, and then 'sudo make install'

3. Clone the existing Makefile but change the definitions of DC, DFLAGS, and DLIBS to read as follows

`    DC     := gdc`
    `PKG    := gtkd-3`
    `DFLAGS := $(shell pkg-config --cflags $(PKG))`
    `DLIBS  := $(shell pkg-config --libs   $(PKG))`

4.  Add -rdynamic to the compilation command:
    $(DC) $(DFLAGS) -o $@ $^ $(DLIBS) -rdynamic
    
5.  Then compile by
        make -f new_makefile