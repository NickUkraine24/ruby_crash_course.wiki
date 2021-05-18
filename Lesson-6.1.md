# HW
0. Create a file with the name `hw6.1`.
1. We have a `Confection` class representing baked desserts below. Your job is to create a ** new subclass** of `Confection`, named `Cupcake`. Cupcakes need to be baked just like other confections, but they also need to be frosted afterward. Write a prepare **method** for your `Cupcake `class that prints `"Baking at 350 degrees for 25 minutes."`, and then prints `"Applying to frost."`. Do this **without duplicating** the puts line from the prepare method of the `Confection` class.
```
class Confection
  def prepare
    puts "Baking at 350 degrees for 25 minutes."
  end
end
```
2. In the [previous HW 4.2 task #3](https://github.com/NickUkraine24/ruby_crash_course/wiki/Lesson-4.2#hw) we created a `Rectangle` class. You need to create a subclass of `Rectangle`, named `Square`. `Square` should **override** the `width=` method to set both the `width` and `height` to the given value when called. It should do the same with the `height=` method (**Don’t worry** about checking whether the values are **negative**). All other methods should be **inherited** from `Rectangle`. The `area` method should work **without** any need to override it.

# Notes
- Merge with [`main` branch](https://github.com/NickUkraine24/ruby_crash_course/wiki/Lesson-1.2#git).

# Links
- Classes, Objects and OOP in Ruby (Russian lang.): [YouTube link](https://www.youtube.com/watch?v=UvRFOdk6zgE&ab_channel=%D0%93%D0%BE%D1%88%D0%B0%D0%94%D1%83%D0%B4%D0%B0%D1%80%D1%8C)