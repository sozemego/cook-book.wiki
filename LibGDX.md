Some useful code snippets for LibGDX game engine.

# Stage
## Camera and Viewport
`
stageCamera = OrthographicCamera()

stageViewport = ScreenViewport(camera)
`
remember to override resize function and resize viewport