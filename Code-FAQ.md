# Why use fseek over File.seek?
I simply prefer a return value (int) over exceptions for simple stuff.

# Why are these gotos?
Due to how a few things are structured, it seems a little more sane to go with gotos. I limit goto usage by small blocks.