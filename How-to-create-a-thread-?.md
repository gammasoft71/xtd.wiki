| [xtd](https://gammasoft71.github.io/xtd/) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](Home) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) |

There are many method to create a simple thread with xtd.

# Using thread class instantiation

The usual first method is to create an instance of the [xtd::threading::thread]() class and associate a [delegate]() with it to run in the thread.
You can [start](), [join](), [detach](), control the [thread priority](), get and set properties and manage the created thread.

```c++

```

# Using the begin_invoke and end_invoke methods of the delegate class

```c++

```


# Using the methods of the thread pool class

```c++

```

# Remarks

You can of course use [std::thread](https://en.cppreference.com/w/cpp/thread/thread) or any other third-party thread library.

# See

* [xtd.core](xtd.core-wiki)
* [Wiki](Home)
