| [Home](https://github.com/gammasoft71/xtd/wiki) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](wiki) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) | [Website](https://gammasoft71.github.io/xtd/) |

# How to create application and run the event loop ?

The application is a static class. The "application" is created when one of the run member methods is called, and destroyed when the method is exited.

The event loop is create too when one of the run member methods is called, and stopped when the method is exited.

## Remarks

To exit the event loop, you must either call the application's exit method, or close the main form.

## Crete an application without form

Call the [run](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#a4ee49410f3156fd66b61c2567a59388e) method without argument.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  application::run();
}
```

## Create application with a main form

# See

* [xtd wiki](wiki)