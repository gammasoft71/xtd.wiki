| [xtd](https://gammasoft71.github.io/xtd/) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](Home) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) |

There are many method to create a simple thread with xtd.

# Using thread class instantiation

The usual first method is to create an instance of the [xtd::threading::thread](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html) class and associate a [delegate](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1delegate_3_01result__t_07arguments__t_8_8_8_08_4.html) with it to run in the thread.
You can [start](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a573cca51d21d56dcf79eaace281b74b0), [join](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a65fc3f1079b67eb775925c7f1cb69a56), [detach](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a5251f21f947f99a446a8bf6fbdd4cf95), control the [priority](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a93f0434156fb0f1d24763a645b9af70c), get and set properties and manage the created thread.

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
