# Ruby


### Errors
###### gem install nokogiri
```bash
cannot load such file -- mkmf (LoadError)
```
```bash
apt-get install ruby-dev
gem install nokogiri
```
Some packages compile extension modules for ruby, so the header files should be installed on the system to do so.
***
### one-liner
```
Array to string:
irb(main):001:0> a = ["a", "b"] => ["a", "b"]
irb(main):002:0> a * ' ' => "a b"
irb(main):005:0> a.join(" ") => "a b"
```