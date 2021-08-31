# HW
0. Create a file with the name `hw6.2`.
1. Create `fruits` method that using **block** for adding **tree** fruits to `result` array in `fruits` method. `fruits` method should return `result` array.
2. Create `Receiver` class that has **public** `public_message` method, **private** `private_message` method and **protected** `protected_message` method. `protected_message` returns message like `"This is protected message from #{name_of_class}"`, `private_message` returns message like `"This is private message from #{name_of_class}"` and `public_message` returns result of the last **two** previous methods. Next, create `Mailbox` class that inheritance from `Receiver` class. Also `Mailbox` class has `mb_public_message` method and `mb_protected_message` method. `mb_protected_message` returns own message like `"This is Mailbox protected message from #{name_of_class}"`. `mb_public_message` returns results of **protected** methods from `Receiver` and `Mailbox` clases and **public** method from `Receiver` class (**messages** needs to consist of **name of inherited class**).

# Notes
- Merge with [`main` branch](https://github.com/NickUkraine24/ruby_crash_course/wiki/Lesson-1.2#git).

# Links
- Ruby Access Control Basics: Public vs Private vs Protected methods [t.ly/5OLE](https://www.youtube.com/watch?v=PX2nYhKlVv4&t=103s&ab_channel=JesusCastello)
- Ruby Convention [https://www.fincher.org/tips/Languages/Ruby/](https://www.fincher.org/tips/Languages/Ruby/)
- Ruby Blocks [https://www.tutorialspoint.com/ruby/ruby_blocks.htm](https://www.tutorialspoint.com/ruby/ruby_blocks.htm)