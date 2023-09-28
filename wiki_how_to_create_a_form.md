| [Home](https://github.com/gammasoft71/xtd/wiki) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](wiki) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) | [Website](https://gammasoft71.github.io/xtd/) |



# How to create a form ?

There are some ways for creating form.

# form instantiation

Create a form with simply invoking the constructor.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form {};
  form1.text("My first form");
  application::run(form1);
}
```


# form inheritance

Instantiate a form and simple call it with the constructor.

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

Call one of create static methods.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form::create("My first form");
  application::run(form1);
}
```
 
# See

* [xtd Wiki](wiki)
