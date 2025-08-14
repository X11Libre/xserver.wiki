This page represents a collection of tasks that can be done by new contributors. If you are unsure whether to add something or make a change to this page, just [talk about it](https://github.com/orgs/X11Libre/discussions/274).

Feel free to work on them, send draft PRs so we can discuss it. 

### c99 style variable declarations

Lots of code is still written for c89, which required variables ontop of functions and didn't support scoped variables.

Goal: declare and initialize variables where needed (instead of ontop)

## request dispatch: move request byteswap from SProc* into Proc*

Extensions have separate dispatch handlers for swapped (starting letter S) and non-swapped case. Future rework (see branch wip/swapping_new) will move that into macros).

As preparational step, the logic from the SProc's shall be moved into corresponding Proc*'s. (if client->swapped is true), so the SProcs can be removed.

## phase out explicit initialization of struct xorg_list

Since commit [include: list.h: allow zero-initialization of struct xorg\_list · X11Libre/xserver@9461072](https://github.com/X11Libre/xserver/commit/9461072ab480aca86a0415eb6d6a3977492658c5), the struct xorg_list doesn't need to be explicitly initialized - having it cleared with zeros is enough. All calls on it will initiialize it on demand.

Thus, we don't need to explicitly call xorg_list_init() anymore, if it's guaranteed that the struct had been zero'ed out before.

## rename the Error() macro in xf86 parser

The name isn't very clear - name should somehow tell that it's only specific to the xf86 config file parser

## static size asserts for X11 protocol structs

Traditionally, the X protocol headers have (manually written) sz_* defines for (network) sizes of the corresponding structs.
Many places of the Xserver using the SIZEOF(typename) macro for retrieving them by given typename, but many others are directly using sizeof() operator.

In general, the structs all should be properly padded, so SIZEOF() and sizeof() should match, and we're free to use sizeof() everywhere.
But just as a precaution (in case there's a bug in X11 protocol headers), there should be compile-time asserts for that.

See: https://github.com/X11Libre/xserver/pull/403

## fbdevhw

* document fbdevhw's FRAMEBUFFER environment variable (-> manpage ?)
* add global config (xorg.conf) option for this (not device specific, but really global)

## old compat wrappers

We've still got lots of old compat wrappers, that aren't needed anymore, eg.

* drivers: support code for ancient Xserver versions (don't need anything below 25.0.0.1 anymore)
* Xserver vs pixman: PICT_* macros
* REGION_NUM_RECTS

## Region* inline functions

* use CARD32 for sizes
* replace REGION_* macros
* new Region API that's using semantically correct types (eg. size_t or CARD32)

## use x_rpcbuf_t for reply payload assembly in request handlers:

* see: https://github.com/X11Libre/xserver/wiki/RPC-refactoring-and-new-(message%E2%80%90based)-transports#1-moving-reply-payload-assembly-into-x_rpcbuf_t
* scan through the Proc* functions
* look for existing commits named like "use x_rpcbuf_t ..."
* look out for SwapLongs() and SwapShorts() calls in Proc* functions
* look out for callers of bytes_to_int32() and direct assignments of rep.length - most of those are still assembling the payloads in their own buffers
* look out for callers of WriteToClient() with anything else than the reply header struct (usually called `rep`)

functions so far identified:

* ProcSyncListSystemCounters()

## inline/replace the SProc*()s

Move the request swapping directly into the corresponding Proc() functions. 
There'll be some `if (client->swapped) { ... }` that's doing all the request swapping logic if necessary.
