```ruby
# Module Functions

Gameloop.run(fps = 60)

Gameloop.quit

# Callbacks

Gameloop.key_pressed do |key|
end

Gameloop.key_released do |key|
end

Gameloop.mouse_pressed do |x, y, button|
end

Gameloop.mouse_released do |x, y, button|
end

Gameloop.update do |dt|
end

Gameloop.draw do
end
```