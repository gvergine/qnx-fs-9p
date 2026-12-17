# Performance and tuning

## Tuning in short

- **Big files:** keep the default `msize` (512 KiB). A smaller one means
  more requests for the same data.
- **Several programs using the share at once:** keep `requests=4` (the
  default) or raise it to 8; `requests=1` makes them take turns.
- **Many `stat`s on a tree that rarely changes on the host:** `cache=MS`
  (for example `cache=5000`) saves the requests of a repeated `ls -l` and
  similar.
- **Small reads and writes** (4 KiB): each one is a request of its own, so
  larger requests move the same data with less work.

## Measure on your own setup

This page gives no figures: they depend on the host, on QEMU and on whether
the guest is emulated. `tests/integration/bench.sh` measures sequential
transfers (`dd`) and operations on many small files on the share. As a
reference it runs the same on the guest's own storage in the same VM; `-L`
leaves that out. The options are in the script's header:

```
tests/integration/bench.sh -m 131072,524288
tests/integration/bench.sh -o cache=5000
```

Repeat a run before comparing two settings.

## What a transfer costs

Each request is copied from the client's message into the DMA buffer, and
in an emulated guest that copy is emulated too. For small requests the fixed
cost of each request (message passing, the virtqueue round trip) outweighs
the copy.

`msize` sets the size of the largest request. With the default settings a
mount uses about 1 MiB of physically contiguous DMA memory per request slot.

## Small files

Every operation is a few 9P round trips (with no cache, each lookup walks
from the root): `stat` is Twalk + Tgetattr + Tclunk (a stat inside the
`stat()` combine message reuses the open's Tgetattr), `rm` is Twalk +
Tgetattr of the directory + Tunlinkat + Tclunk after the client's own
`lstat`. Non-root users pay one more Tgetattr per directory of the path for
the search-permission check.

## Concurrent requests

With `requests=1` a second client only gets the time that the first one
leaves over. With `requests=4` (the default) up to four requests are in
flight, so two clients can run side by side on a guest with two CPUs.

## Metadata cache (`cache=MS`)

The first listing after writing files gains nothing, because writing a file
drops its cache entry. A repeated one sends no 9P request per file while the
entries are valid. Creates, opens and unlinks are unchanged: they always go
to the server.
