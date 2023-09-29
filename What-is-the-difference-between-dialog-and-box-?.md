| [Home](https://gammasoft71.github.io/xtd/) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](Home) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) |

All standard [dialogs](https://gammasoft71.github.io/xtd/reference_guides/latest/group__dialogs.html) are defined with two classes: dialog and box.

For example, for the message dialog we have: [message_dialog](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1message__dialog.html) and [message_box](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1message__box.html).
And for about dialog we have: [about_dialog](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1about__dialog.html) and [about_box](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1about__box.html).
And so on.

[Dialog classes](https://gammasoft71.github.io/xtd/reference_guides/latest/group__dialogs.html) contain properties and methods. You must instantiate it, define its properties, then display it and retrieve the result if necessary.

Box classes are static classes that only contain an overload of the show method with different parameters.

Use the version you prefer. The result will be the same.

# message dialog

```c++
#include <xtd/forms/application>
#include <xtd/forms/button>
#include <xtd/forms/message_dialog>

using namespace xtd::forms;

auto main()->int {
  auto message = message_dialog {};
  message.buttons(xtd::forms::message_dialog_buttons::ok_cancel);
  message.icon(xtd::forms::message_dialog_icon::question);
  message.message("What do you thing about message dialog ?");
  message.text("Message");

  auto form1 = form::create("How to use the message dialog");
  auto button1 = button::create(form1, "Click me", {10, 10});
  button1.click += [&] {
    message.show_sheet_dialog(form1);
  };
  
  application::run(form1);
}
```

# message box

```c++
#include <xtd/forms/application>
#include <xtd/forms/button>
#include <xtd/forms/message_box>

using namespace xtd::forms;

auto main()->int {
  auto form1 = form::create("How to use the message dialog");
  auto button1 = button::create(form1, "Click me", {10, 10});
  button1.click += [&] {
    message_box::show(form1, "What do you thing about message dialog ?", "Message", xtd::forms::message_box_buttons::ok_cancel, xtd::forms::message_box_icon::question);
  };
  
  application::run(form1);
}
```

# See

* [xtd.forms](xtd.forms-wiki)
* [Wiki](Home)

