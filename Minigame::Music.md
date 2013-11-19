```ruby
# Class Attributes

Music.volume

# Class Methods

Music.load(filepath)

# Instance Attributes

music = Music.load("BGM.ogg")

music.volume

music.length

# Instance Methods

music.play(loop:false, volume:100)

music.stop

music.seek(time)
```