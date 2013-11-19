# API

* [[Minigame]]
* [[Minigame::Color]]
* [[Minigame::Display]]
* [[Minigame::Image]]
* [[Minigame::Graphics]]
* [[Minigame::Font]]
* [[Minigame::Gameloop]]
* [[Minigame::Mouse]]
* [[Minigame::Key]]
* [[Minigame::Audio]]
* [[Minigame::Music]]
* [[Minigame::Sound]]

# TO DO

* Add Joystick module

# Getting Started

## Allegro 5 install

### Ubuntu:

```bash
sudo apt-get install liballegro5.0 liballegro5-dev
```

### Windows:

download binary from https://www.allegro.cc/files or http://targonski.nazwa.pl/thedmd/allegro

## Build mruby-minigame

### Ubuntu:

Edit your build_config.rb

```ruby:build_config.rb
  conf.gem :github => 'bggd/mruby-minigame'
```

Build mruby.

```bash
rake
```

### Windows:

Edit your build_config.rb

```ruby:build_config.rb
  conf.gem :github => 'bggd/mruby-minigame'

  conf.cc.include_paths << 'allegro 5 include folder'
  conf.linker.library_paths << 'allegro 5 lib folder'
  conf.linker.libraries << %w(allegro-5.0.10-monolith-md)
```
We recommend the release build if a your game distributing.

example:

```ruby
  conf.cc.cflags = [ENV['CFLAGS'] || %w(/c /nologo /W3 /MD /O2 /DHAVE_STRING_H /DNO_GETTIMEOFDAY /D_CRT_SECURE_NO_WARNINGS)]
```

Build mruby.

```ruby
rake
```

Make sure the allegro 5 dll are added to bin folder.



