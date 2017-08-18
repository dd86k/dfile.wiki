# Why use fseek over File.seek?
I simply prefer a return value (int) over exceptions for simple stuff. Besides, I'm not doing anything complicated.

# Why are you using goto?
Due to how a few things are structured, it seems a little more sane to go with gotos (small blocks!). I limit goto usage by small blocks.

# Why use printf?
Speed, since I'm not doing anything fancy, I find it acceptable to use. However, as soon as I get multi-byte encoding issues from printf, I'll revert it back to `writef`. It also generates less machine code!