# sdl3

[SDL 3](https://libsdl.org) for hkl: windows, 2D drawing, events and time. It binds
SDL 3.4.22.

```
import sdl3;

void!SdlError run() {
    Sdl sdl = new Sdl()?;
    Window window = new Window(ref sdl, "hello", 640, 480)?;
    Renderer renderer = new Renderer(ref window)?;
    mut bool running = true;
    while running {
        for (Event event in (ref sdl).events()) {
            switch by event {
                Event::Quit => { running = false; }
                Event::KeyDown key => { if key.key == Key::Escape { running = false; } }
                default => {}
            }
        }
        (ref renderer).set_draw_color(Color::black())?;
        (ref renderer).clear()?;
        (ref renderer).set_draw_color(new Color(240, 180, 40, 255))?;
        (ref renderer).fill_rect(new Rect(100.0, 100.0, 50.0, 50.0))?;
        (ref renderer).present()?;
        delay(16);
    }
    return;
}
```

`examples/bounce` is a complete program: `hklc run examples/bounce/main.hkl`.

## What it has

- `Sdl`: SDL from `SDL_Init` to `SDL_Quit`. There is one at a time, and it stays on
  the thread that made it.
- `Window`: made with an `Sdl`, which it keeps alive. Its title and its size.
- `Renderer`: made for a `Window`, which it keeps alive. The draw color, `clear`,
  rectangles filled and outlined, lines, points, `present`, vsync.
- Events: `(ref sdl).events()` gives `Event` values for a `for` loop: `Quit`,
  `KeyDown` and `KeyUp` with a `Key`, `MouseMotion`, `MouseButtonDown` and
  `MouseButtonUp`; every other event is `Other` with its number.
- `ticks()` and `delay(milliseconds)`, `version()` and `version_text()`.
- A failure is an `SdlError` with what `SDL_GetError` says.

What SDL has beyond this is in `sdl3::raw`, every declaration of `SDL.h`, called in
`unsafe`.

## Using it

In `hkl.toml`:

```
[dependencies]
sdl3 = { git = "https://github.com/Hyper-Kepler-Language/common-sdl3", version = "0.1" }
```

or, from a clone, `sdl3 = "../common-sdl3"`.

The program is linked with the SDL3 library (`[link] libraries = ["SDL3"]`), so SDL 3
has to be on the system:

- Windows: take `SDL3-devel-3.x.y-VC.zip` from the
  [releases of SDL](https://github.com/libsdl-org/SDL/releases). Put `SDL3.lib`
  where the linker finds it (the directory of the program's package with
  `[link] search`, or the `LIB` path) and `SDL3.dll` beside the program.
- Linux: the package of the distribution (`libsdl3-dev` on Debian and Ubuntu,
  `SDL3-devel` on Fedora, `sdl3` on Arch), or SDL built from source with CMake.

## Systems

The package has a raw layer for each system it is made for: `raw.windows-x64.hkl`,
`raw.linux-x64.hkl` and `raw.linux-arm64.hkl`. `import raw;` takes the one of the
system the program is built for.

## Making the raw layer again

The raw files are made by `hklc bind` from SDL's headers in `c/include`, in the repository's directory, on
the system each is for:

```
hklc bind c/include/SDL3/SDL.h -o . --target x86_64-linux-gnu -I c/include --name sdl3 --check
```

with `--target` `x86_64-pc-windows-msvc`, `x86_64-linux-gnu` or `aarch64-linux-gnu`;
it writes `raw.<system>-<processor>.hkl`. `--check` builds a program of C and one of
hkl and compares the layout of every struct. CI makes each file again on its system
and fails when it differs from the one here. `lib.hkl` is written by hand; the command
never changes it.

## License

MIT, see `LICENSE`. SDL and its headers in `c/` are under the zlib license (`c/LICENSE.txt`).
