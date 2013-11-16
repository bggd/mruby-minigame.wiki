```ruby
# Class Methods

Image.new(width, height, color=Color.rgb)

Image.load(filepath)

Image.target(img) do
 # drawing stuff
end

Image.hold_drawing(bool)

Image.hold_drawing?

# Instance Attributes

img = Image.load("hero.png")

img.w
img.h
```