# Why did you make dfile?

file is an awesome tool, I love it.

However, while file is being used on most popular Linux and BSD (*BSD, macOS, etc.) distributions, there are still no Windows builds available officially. This was the main reason why I started dfile, I wanted a file for myself to use on Windows and carry around in a portable manner.

There is a [GnuWin32](http://gnuwin32.sourceforge.net/packages/file.htm) port available (v5.03), although you'll need to fetch regex2.dll and zlib1.dll somewhere (and probably the magic files and set things up properly).

The rest are minor details.

By __default__, file will append the filename to the output stream, and I found that silly since the filename is already specified in the input stream.

It is noticeable in dfile of the simplicity of the output which could lead people to believe that I didn't like file's output. Well, this is partially true. As a developer, I can understand the entirety of file's output of an ELF file, but to the regular user, that may be too much. Either way, it's likely I overthought this section.

More information! It was quite something to outperform file, but it was worth it.

And finally, I wanted to explore the vast canyon that is file formats and how to deal with them in general.

# I compiled dfile and it won't give me the symlink target!
See the [Windows and Symlinks](https://github.com/dd86k/dfile/wiki/Windows-and-Symlinks) Wiki article.