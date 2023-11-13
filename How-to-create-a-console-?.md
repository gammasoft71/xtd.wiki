| [xtd](https://gammasoft71.github.io/xtd/) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](Home) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) |

You can create a console application simply by using the static methods of the [xtd::console](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1console.html) class.

```c++
#include <xtd/console>
 
using namespace xtd;
 
auto main()->int {
  console::write("Hello ");
  console::write_line("World!");
  console::write("Enter your name: ");
  ustring name = console::read_line();
  console::background_color(console_color::blue);
  console::foreground_color(console_color::yellow);
  console::write("Good day, ");
  console::write(name);
  console::write_line("!");
}
```

The [xtd::console](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1console.html) class contains numerous properties and methods to help you control the terminal, cursor, colors and standard input, output and error streams.

See [Guides](https://gammasoft71.github.io/xtd/docs/documentation/Guides) and [Reference Guide](https://gammasoft71.github.io/xtd/reference_guides/latest/index.html) for more informations.

# See

* [xtd.core](xtd.core-wiki)
* [Wiki](Home)
