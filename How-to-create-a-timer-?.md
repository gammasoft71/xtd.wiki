| [xtd](https://gammasoft71.github.io/xtd/) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](Home) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) |

There are many method to create a timer with xtd.

# Using xtd::threading::timer class instantiation

```c++

```

# Using xtd::timers::timer class instantiation

```c++
#include <xtd/diagnostics/stopwatch>
#include <xtd/threading/timer>
#include <xtd/console>

using namespace xtd;
using namespace xtd::diagnostics;
using namespace xtd::threading;

auto main()->int {
  auto stopwatch1 = stopwatch::start_new();
  console::write_line("start at {}", stopwatch1.elapsed());

  auto timer1 = timer([&] {
    console::write_line("do something at {}", stopwatch1.elapsed());
  }, 200_ms, 100_ms);
  
  thread::sleep(1000_ms);
  timer1.close();
  
  console::write_line("stop at {}", stopwatch1.elapsed());
}
```

# Using xtd::forms::timer class instantiation

```c++
#include <xtd/diagnostics/stopwatch>
#include <xtd/timers/timer>
#include <xtd/console>

using namespace xtd;
using namespace xtd::diagnostics;
using namespace xtd::threading;
using namespace xtd::timers;

auto main()->int {
  auto stopwatch1 = stopwatch::start_new();
  console::write_line("start at {}", stopwatch1.elapsed());

  auto timer1 = timer(100_ms);

  timer1.elapsed += [&] {
    console::write_line("do something at {}", stopwatch1.elapsed());
  };
  
  timer1.enabled(true);
  thread::sleep(1000_ms);
  timer1.enabled(false);

  console::write_line("stop at {}", stopwatch1.elapsed());
}
```

# Remarks

You can of course use your own timer or any other third-party thread library.

# See

* [xtd.core](xtd.core-wiki)
* [Wiki](Home)
