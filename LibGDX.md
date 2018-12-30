Some useful code snippets for LibGDX game engine.

# Stage
## Camera and Viewport
stageCamera = OrthographicCamera()

stageViewport = ScreenViewport(camera)

remember to override resize function and resize viewport

# Screen
## Clear screen
Gdx.gl.glClearColor(0f, 0f, 0f, 1f)

Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT)

Gdx.gl.glEnable(GL20.GL_BLEND)

Gdx.gl.glBlendFunc(GL20.GL_SRC_ALPHA, GL20.GL_ONE_MINUS_SRC_ALPHA)

