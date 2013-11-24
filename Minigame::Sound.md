```ruby
# Class Attributes

Sound.volume

# Class Methods

Sound.load(filepath)

# Instance Attributes

# reserve_size is a size of sound pool for mult play at the same time.
sfx = Sound.load("coin.wav", reserve_size = 8)

sfx.volume

# Instance Methods

sfx.play(loop:false, volume:100)
```