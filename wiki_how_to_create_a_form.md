| [Home](https://github.com/gammasoft71/xtd/wiki) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](wiki) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) | [Website](https://gammasoft71.github.io/xtd/) |

# How to create a form ?

There are some ways for creating form.

# form instantiation

Create a [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html) with simply invoking the [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html#a2c17d15f2b2a24ce884f94ad09ff067e) constructor.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form {};
  form1.text("My first form");
  application::run(form1);
}
```

# Inheritance from the form

Instantiate a [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html) and simple call it with the [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html#a2c17d15f2b2a24ce884f94ad09ff067e) constructor.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

class form_main : public form {
public:
  form_main() {
    text("My first form");
  }
};

auto main()->int {
  application::run(form_main {});
}
```

# Use create method

Call one of [create](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html#ae87b5364173b5ac67b6453482a5864a0) static methods.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form::create("My first form");
  application::run(form1);
}
```

# Remarks

This applies to all xtd framework [controls](https://gammasoft71.github.io/xtd/reference_guides/latest/group__controls.html). 
 
# See

* [xtd wiki](wiki)
