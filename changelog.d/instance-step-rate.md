### Added

- Add `gpu.Features.InstanceStepRate`, false on WebGPU and older Android runtimes. (#6258 by @houko)

### Fixed

- Apply a vertex buffer's `StepRate` on Direct3D 11, OpenGL, OpenGL ES and WebGL 2. (#6258 by @houko)
- Return `ErrUnsupported` for a `StepRate` above 1 on devices that can't share an element between instances. (#6258 by @houko)
