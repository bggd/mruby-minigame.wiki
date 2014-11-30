# API

* [[Minigame]]
* [[Minigame::Color]]
* [[Minigame::Display]]
* [[Minigame::Image]]
* [[Minigame::Graphics]]
* [[Minigame::Gameloop]]
* [[Minigame::Mouse]]
* [[Minigame::Key]]
* [[Minigame::Audio]]
* [[Minigame::Music]]
* [[Minigame::Sound]]

# TO DO

* Add Joystick module

# mruby-minigame extentions

- [mruby-minigame-font](https://github.com/bggd/mruby-minigame-font)
- [mruby-minigame-bmfont](https://github.com/bggd/mruby-minigame-bmfont)

# Getting Started

## Installing Allegro 5

### Ubuntu:

```bash
sudo apt-get install liballegro5-dev
```

### Windows:

download binary from https://www.allegro.cc/files or http://targonski.nazwa.pl/thedmd/allegro

## Building mruby-minigame

### Ubuntu:

Edit your build_config.rb

```ruby:build_config.rb
  conf.gem :github => 'bggd/mruby-minigame'
```

Build mruby.

```bash
ruby ./minirake
```

### Windows:

Edit your build_config.rb

```ruby:build_config.rb
  conf.gem :github => 'bggd/mruby-minigame' do |g|
    g.cc.include_paths << 'path to allegro 5 include folder'
    g.linker.library_paths << 'path to allegro 5 lib folder'
    g.linker.libraries << 'allegro-5.0.10-monolith-md'
  end
```

Build mruby.

```ruby
ruby minirake
```

Make sure the allegro 5 dll are added in bin folder.



