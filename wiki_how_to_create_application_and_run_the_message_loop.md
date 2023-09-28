| [Home](https://github.com/gammasoft71/xtd/wiki) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](wiki) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) | [Website](https://gammasoft71.github.io/xtd/) |

# How to create application and run the message loop ?

The [application](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html) is a static class. The "application" is created when one of the [run](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#ad9f33fc4a9bfe8735d80ebabdeb7f3f2) member methods is called, and destroyed when the method is exited.

The message loop is started too when one of the run member methods is called, and stopped when the method is exited.

## Remarks

To exit the message loop, you must either call the application's [exit](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#a1f7d29b0aeda0c96f5acc4e38ad5902a) or [exit_thread](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#a7cd6fe69c23173cb2dabae8f6c7a1690) method, or [close](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html#aa15c46b6ffb3f8df16dab0d6edf796bf) the main [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html).

## Crete an application without form

Call the [run](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#a4ee49410f3156fd66b61c2567a59388e) method without argument.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  application::run();
}
```

## Crete an application without main form

Create a [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html), show it and call the [run](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#a4ee49410f3156fd66b61c2567a59388e) method without argument.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form {};
  form1.text("My first application");
  form1.show();
  application::run();
}
```

## Create application with a main form

Simply create a [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html) and pass it as a parameter to the [run](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#ad9f33fc4a9bfe8735d80ebabdeb7f3f2) method.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form {};
  form1.text("My first application");
  application::run(form1);
}
```

## Create application with application_context and a main form

Create a [form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1form.html) and an [application_context](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application__context.html). Use the [application_context](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application__context.html) as parameter of the application [run](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application.html#ab79aa8eba69cde497bae6657cb11eab8) method.

The [application_context](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application__context.html) is used to modify the main form at any time. In fact, the [main_form](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1application__context.html#a0c2eeef4bb20a6c077a925896a9024e4) property is used to modify the main form or simply not to designate one.

```c++
#include <xtd/forms/application>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form {};
  form1.text("My first application");
  
  auto context = application_context {form1};
  
  application::run(context);
}
```

# See

* [xtd wiki](wiki)