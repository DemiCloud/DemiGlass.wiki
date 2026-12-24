# DemiGlass (unstable, pre-1.0, no compatibility promises)

Simple, fast, cross-platform GUI toolkit for Go, no cgo. Win32-style controls.

The GUI is a tool; the application is the product. DemiGlass is not a game engine, a web renderer or a wrapper over a heavyweight GUI framework. It started because we needed native Go applications without cgo, without an embedded browser and without a framework to fight; after building applications on Win32 and SDL, maintaining a GUI per application cost more than building the infrastructure once.

Constraints: pure Go (no cgo), minimal pure-Go dependencies, no embedded browser or heavyweight runtime, native window integration, consistent widgets and behaviour, the terminal as a first-class backend, and application-oriented rather than graphics-oriented APIs.

Pages: [Packages](Packages) · [Design](Design) · [Roadmap](Roadmap) · [Terminal backend](Terminal-Backend)

Repo: https://github.com/DemiCloud/DemiGlass (MIT licence)
