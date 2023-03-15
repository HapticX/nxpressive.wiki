Let's start to write your program ...  
`main.nim`
```nim
import hapticx

var
  app = newApp("My own app")
  scene = newHScene()
  canvas = newHCanvas()

scene.addChild(canvas)
canvas.drawRect(0, 0, 50, 50, WhiteClr)
canvas.drawRect(48, 48, 64, 64, RedClr)

app.main = scene
app.run()
```

Then, let's compile it!
# Vulkan
```bash
nim c -r -d:vulkan main.nim
```
# OpenGL
## Win
```bash
nim c -r -d:useGlew --passC:"-I.\path\to\glew\inlcude"  --passL:"-L.\path\to\glew\lib\Release\x64"
```
## Unix
```bash
nim c -r -d:useGlew --passC:"-I/path/to/glew/inlcude"  --passL:"-L/path/to/glew/lib/Release/x64"
```