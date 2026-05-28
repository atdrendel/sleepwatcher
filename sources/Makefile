#
#	Makefile for sleepwatcher
#
#	21.11.2004 bb	created
#	05.05.2005 bb	removed Carbon framework, target clean added
#	23.04.2006 bb	produce a Universal binary of sleepwatcher
#	02.04.2010 bb	-macosx-version-min=10.3 => 10.4
#	26.12.2018 bb	modified for 64-bit build, PowerPC now optional
#	28.05.2026	build 64-bit Universal binary for Apple Silicon and Intel
#

CFLAGS= -O3 -Wall -Wextra -Wno-unused-parameter -mmacosx-version-min=15.0 -arch arm64 -arch x86_64
LIBS= -framework IOKit -framework CoreFoundation

BINDIR=/usr/local/sbin
MANDIR=/usr/local/share/man

sleepwatcher: sleepwatcher.c
	$(CC) $(CFLAGS) -o sleepwatcher sleepwatcher.c $(LIBS)

install: sleepwatcher ../sleepwatcher.8
	mkdir -p $(BINDIR)
	install -o root -g wheel -m 755 sleepwatcher $(BINDIR)
	mkdir -p $(MANDIR)/man8
	install -o root -g wheel -m 644 ../sleepwatcher.8 $(MANDIR)/man8

clean:
	rm -f sleepwatcher
