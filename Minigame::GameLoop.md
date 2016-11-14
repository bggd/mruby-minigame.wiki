```ruby
# Module Functions

GameLoop.run(fps = 60)

GameLoop.quit

# Callbacks

GameLoop.key_pressed do |key|
end

GameLoop.key_released do |key|
end

GameLoop.mouse_pressed do |x, y, button|
end

GameLoop.mouse_released do |x, y, button|
end

GameLoop.update do |dt|
end

GameLoop.draw do
end
```