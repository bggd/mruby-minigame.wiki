```ruby
# Module Methods

Display.create(width, height, title:"mruby-minigame", vsync:true, fullscreen:false, multisample:0, icon:"")

Display.clear(color = Color.rgb(255, 255, 255))

Display.flip

Display.screenshot

# mode - :alpha, :additive, :subtractive, :premultiplied
Display.blend_mode(mode)

# Module Attributes

Display.w

Display.h
```