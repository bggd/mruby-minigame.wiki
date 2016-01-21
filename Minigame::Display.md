```ruby
# Module Methods

Display.create(width, height, title:"mruby-minigame", vsync:true, fullscreen:false, multisample:0)

Display.clear(color = Color.rgb(255, 255, 255))

Display.flip

Display.render_target(image) do
  # drawing stuff for image
end

Display.set_scissor(x, y, w, h)

Display.get_scissor #=> [x, y, w, h]

Display.toggle_fullscreen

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

Display.set_title(title)

Display.set_icon(image)

# Module Attributes

Display.w

Display.h
```