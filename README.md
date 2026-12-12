# Graphics context library for RISC OS

[![Build status](https://github.com/gerph/riscos-gcontext/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/gerph/riscos-gcontext/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-blue)](LICENSE)

This repository holds a library to abstract the graphics context
for use inside RISC OS components.
It is intended for use with the RISC OS 64 project (which aims to bring RISC OS
towards a 64-bit system).

The graphics context provides an abstracted interface for graphics operations,
so that the RISC OS components do not have to worry about the direct access to
the graphics primitives and can instead target an interface that allows them
to be retargetted more easily.

The idea is that if the interface changes in RISC OS, or the interfaces need to
be tested on other systems, merely matching the interface will be all that is
required.

The library is part of the RISC OS 64 project, and is currently used within
the WindowManager components. Historically, this library has been used in many
private projects, and in a
[slide presentation system](https://github.com/gerph/riscos-presenter).

The library is currently maintained, and is used on both 32-bit and 64-bit
RISC OS systems.

```mermaid
flowchart LR
    code(["Your drawing code"])
    border["Border drawing"]
    gc["gcontext_t<br/>drawing operations"]

    code --> gc
    code --> border --> gc

    gc --> vdu["Screen back end"] --> screen(["RISC OS display"])
    gc --> drawfile["DrawFile back end"] --> dfout(["DrawFile<br/>in a file or memory"])
    gc --> svg["SVG back end"] --> svgout(["SVG<br/>in a file or memory"])
    gc --> record["Recording back end"] --> records(["Records<br/>for tests to examine"])
```

## Using the library

You need 32-bit or 64-bit RISC OS, and a C compiler.

Download `GContext-<version>.zip` from the
[latest release](https://github.com/gerph/riscos-gcontext/releases/latest).
It holds a `Lib.GContext` directory containing the headers and libraries.
Extract it, keeping the RISC OS filetypes, and add the `Lib` directory to the
C library path:

    Set C$Path <directory>.Lib.,<C$Path>

Include the headers with the library name:

```c
#include "GContext/gcontext.h"  /* contexts and drawing operations */
#include "GContext/border.h"    /* borders */
#include "GContext/screen.h"    /* screen size and graphics window */
#include "GContext/gcrecord.h"  /* examining a recording */
```

In your makefile, search `C:` for headers and link with the library:

```makefile
INCLUDES   = C:
LIBS       = ${CLIB} C:GContext.o.libGContext
```

Modules link with `C:GContext.o.libGContextzm` instead.

## Usage

Create a context for the back end you want, then draw by calling the operations
in it. Coordinates are in OS units, with y increasing upwards, and colours are
made with `COLOUR_RGB(red, green, blue)`.

This program draws to an SVG file:

```c
#include <stdlib.h>

#include "GContext/gcontext.h"

static void draw(gcontext_t *gc)
{
    gc->rectangle_fill(gc, COLOUR_RGB(221, 221, 221), 0, 0, 640, 384);
    gc->triangle_fill(gc, COLOUR_RGB(204, 0, 0), 96, 112, 192, 224, 288, 112);
}

int main(void)
{
    gcontext_t *gc = gcontext_initsvg("picture_svg");

    if (gc == NULL)
        return EXIT_FAILURE;

    draw(gc);
    gcontext_svg_finalise(gc);  /* writes the file */
    gcontext_destroy(gc);

    return EXIT_SUCCESS;
}
```

To draw on the screen instead, create the context with `gcontext_initvdu(2)`
and leave out the call to finalise it. `draw()` does not change.

A longer example, [c/example_svg](c/example_svg), also draws borders, text,
a filled path and lines. It produces this picture:

![Bordered panel containing a text heading, a red triangle, a green pentagon, and solid, dashed and dotted blue lines](docs/images/example.svg)

Text in SVG output is positioned using RISC OS font measurements, but drawn
with the viewer's fonts, so its width may differ slightly.

## Back ends

| Back end  | Create with | Complete with |
|-----------|-------------|---------------|
| Screen    | `gcontext_initvdu(fonts)` | |
| DrawFile  | `gcontext_initdrawfile(filename)` or `gcontext_initdrawfilememory(memory, size)` | `gcontext_drawfile_finalise(gc)` |
| SVG       | `gcontext_initsvg(filename)` or `gcontext_initsvgmemory(memory, size)` | `gcontext_svg_finalise(gc)` |
| Recording | `gcontext_initrecord()` | |

Release every context with `gcontext_destroy(gc)`.

For the screen, `fonts` selects how text is drawn: `0` uses the system font,
`1` uses the Font Manager, and `2` uses the Font Manager but falls back to the
system font if a font is not available.

The screen back end remembers the graphics colour, the font colours and the
VDU 5 character size which it last set, and does not set them again while they
are unchanged, which saves many slow calls when a screen is drawn in a few
colours. These belong to the whole VDU system, so the context cannot tell when
something else changes them: call `gcontext_invalidate(gc)` at the start of
each redraw, and whenever other code may have drawn, or changed the mode or
palette, since the context last drew. Other back ends ignore the call.

The DrawFile back end also has `_scaled` forms of its calls, which scale and
move the output. With a memory output, pass a `NULL` buffer to find the size
needed (`gcontext_drawfile_datasize(gc)` or `gcontext_svg_datasize(gc)`).

A DrawFile's and an SVG's bounds are normally those of what is drawn, which
includes the full bounds of each font's text. A drawing of a page with a fixed
size can give its bounds instead, with `gcontext_drawfile_setbounds(gc, &box)`
or `gcontext_svg_setbounds(gc, &box)`: the DrawFile's header, or the SVG's size
and `viewBox`, are then the box (and an SVG shows nothing beyond it).

Not every back end supports every operation:

| Operation | Screen | DrawFile | SVG | Recording |
|-----------|--------|----------|-----|-----------|
| Rectangles, triangles and lines | Yes | Yes | Yes | Yes |
| Filled paths (`fill_start` and so on) | No | Yes | Yes | Yes |
| Text | Yes | Yes | Yes | Yes |
| Clipping | Yes | Whole objects only | Yes | Yes |
| Image plotting (`image_plot_file`, `image_plot_data`) | Yes | No | No | Yes |
| Sprite tiling (`tile_fill`) | Yes | No | No | Yes |

An unsupported operation is `NULL` in the context, so check `fill_start` and the
image operations before calling them if your code may be given any back end.
The DrawFile back end drops objects which lie wholly outside the clipping
rectangle, but does not cut those which cross it. The recording back end notes
each operation instead of drawing it.

The file back ends draw what the screen draws. Text is painted with no box
behind it in every back end: the background colour given with the text is only
what anti-aliased text is blended towards on the screen, so fill a box yourself
if you want one. (Before 0.13 the DrawFile and SVG back ends filled the text's
bounds with the background colour.)

A filled rectangle covers both of its corners, as the screen fills the pixels at
both, so a cell 32 units wide at x is filled from x to x + 31. The DrawFile and
SVG back ends therefore draw a filled rectangle to 1 OS unit beyond its higher
corner, so that neighbouring rectangles meet with no gap. Before 0.13 they drew
it only to the higher corner, which left a hairline between rectangles; files
made by programs using 0.13 have their filled rectangles 1 OS unit larger.
Outlined rectangles are lines, and are drawn as before.

SVG documents are plain ASCII, declared as UTF-8: text characters above 127
are written as character references (`&#188;`), so a document is read
correctly whatever encoding a viewer assumes. Latin-1 text (the RISC OS
default) gives the right characters; the RISC OS characters at &80-&9F are
written as their codes, and are not mapped to their Unicode equivalents.
Control characters other than tab, LF and CR are left out, as XML does not
allow them. Text is given at the height its font was found at, and stretched
(`textLength`) to the width the RISC OS font measured, so that a font found
wider or narrower than it is high keeps its proportions, and text takes the
room it takes on the screen. Before 0.13 documents were declared as UTF-8 but
written in Latin-1, so text with characters above 127 made them unreadable,
and text was sized by the height of the font's bounding box, which made it
larger than asked for, with its width left to the viewer's font.

Image plotting on the screen needs the ImageFileRender module, with a renderer
for the file type.

### Memory

The library allocates its memory through the C library unless its client says
otherwise. A module's C library allocates every block in the RMA, which all
modules share; a DrawFile or SVG of a busy drawing needs thousands of small
blocks (an object, its text and the output for each piece). A module can give
the library functions that allocate from its own dynamic area or pool instead,
before it makes any context:

```c
static const gcontext_allocator_t allocator = {
    my_alloc, my_realloc, my_free      /* as malloc, realloc and free */
};

gcontext_setallocator(&allocator);     /* in the module's initialisation */
...
gcontext_setallocator(NULL);           /* back to the C library, once no
                                          context is left */
```

The setting is the library's, and so belongs to the one program or module
which links it.

The calls are described in [h/gcontext](h/gcontext), [h/border](h/border),
[h/screen](h/screen) and [h/gcrecord](h/gcrecord).

## Testing drawing code

`gcontext_initrecord()` makes a context that records every operation it is
given, rather than plotting it, so that code which draws can be tested without
a screen. The records (`gcrecord.h`) say what was called, with which arguments,
in what order and under which clip rectangle, and can be dumped as text. Fonts
have metrics the test sets, so text measures predictably. The back end uses no
RISC OS call: it is tested on a host as well (`make -C tests/host`, which needs
only a C compiler) and on RISC OS (`MakefileTestRecord,fe1` builds `test_record`).

## Related projects

* [riscos-gcontext-example](https://github.com/gerph/riscos-gcontext-example) —
  an example program using the library, which also shows how to fetch it during
  a CI build.
* [riscos-presenter](https://github.com/gerph/riscos-presenter) — a slide
  presentation system.

## Developer notes

Build and export the library for 64-bit and 32-bit systems:

    riscos-amu BUILD64=1
    riscos-amu BUILD64=1 export
    riscos-amu
    riscos-amu export

Run the tests of the recording back end, on the host and then on RISC OS:

    make -C tests/host
    riscos-amu -f MakefileTestRecord,fe1
    riscos-build-run aif32 --command aif32.test_record

Check that the DrawFile and SVG back ends draw what the screen does (this needs
the Font Manager, so it runs under Pyromaniac locally):

    riscos-amu -f MakefileTestFiles,fe1 test

Count the SWIs the screen back end makes for a teletext-like screen, with the
cached state (`0` for the system font, `2` for the Font Manager; add `uncached`
to forget the state before every operation, as the library did before 0.11):

    riscos-amu -f MakefileTestVDUState,fe1
    riscos-run --config graphics.implementation=cairo --config timings.swi=yes \
               --command "aif32.test_vdustate 2"

Build the example program, run it on RISC OS and update the picture above:

    riscos-amu -f MakefileExample,fe1 image

The CI builds the library and the example program for 64-bit and 32-bit
systems, and runs the host tests. Pushing a tag whose name starts with `v`
makes it create a draft release, if these succeed.

## Licence

MIT licence, copyright (c) 2026 Gerph. See [LICENSE](LICENSE).
