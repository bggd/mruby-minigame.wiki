```ruby
# Module Methods

Display.create(width, height, title:"mruby-minigame", vsync:true, fullscreen:false, multisample:0, icon:"")

Display.clear(color = Color.rgb(255, 255, 255))

Display.flip

Display.screenshot(filename)

# mode - :alpha
#        :screen
#        :additive
#        :subtractive
#        :premultiplied
#        :multiplicative
#        :replace
# default blender is :alpha
Display.set_blender(mode)

Display.get_blender

# Module Attributes

Display.w

Display.h
```