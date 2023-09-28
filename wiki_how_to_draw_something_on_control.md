| [Home](https://github.com/gammasoft71/xtd/wiki) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](wiki) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) | [Website](https://gammasoft71.github.io/xtd/) |

# How to draw something on control ?

There are several ways of for drawing something on control.

**The following ways work with all controls on all platforms.**

# paint event

Add event handler to the [paint](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#a9807bd96bb4688bf38e796a165c734c1) event. This is the most frequent case, as it can be used with or without inheritance from the form class.

```c++
#include <xtd/forms/application>
#include <xtd/drawing/brushes>

using namespace xtd;
using namespace xtd::drawing;
using namespace xtd::windows::forms;

auto main()->int {
  auto form1 = form {};
  form1.paint += [&](object& sender, paint_event_args& e) {
    e.graphics().fill_ellipse(brushes::dodger_blue(), e.clip_rectangle());
  };

  application::run(form1);
}
```

# on_paint method

Overload the [on_paint](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#a6ce7a31032401e0b2f306e3b8373d367) method. This case can only be used by inheritance from the form class.

```c++
#include <xtd/forms/application>
#include <xtd/drawing/brushes>

using namespace xtd;
using namespace xtd::drawing;
using namespace xtd::windows::forms;

class form_main : public form {
protected:
  void on_paint(paint_event_args& e) override {
    form::on_paint(e);
    e.graphics().fill_ellipse(brushes::dodger_blue(), client_rectangle());
  }
};

auto main()->int {
  application::run(form_main {});
}
```

# wnd_proc method

Overload the [wnd_proc](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#ac75d78bfc73154decabddc734cd28096) method. This case can only be used by inheritance from the form class.

```c++
#include <xtd/forms/application>
#include <xtd/drawing/brushes>

using namespace xtd;
using namespace xtd::drawing;
using namespace xtd::windows::forms;

class form_main : public form {
protected:
  void wnd_proc(message& message) override {
    form::wnd_proc(message);
    if (message.msg() == WM_PAINT) {
      auto graphics = create_graphics();
      graphics.fill_ellipse(brushes::dodger_blue(), client_rectangle());
    }
  }
};

auto main()->int {
  application::run(form_main {});
}
```

# background_image method

Create an [image](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1drawing_1_1image.html) from a file, from resources or create your own image and add it to the control as a background image with the [background_image](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#ae019b1b8cb64644a8c4c212e2ccc8b99) method and modify its layout with [background_image_layout](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#a7965734ef94f1f6acc94a3c66b999860).

```c++
#include <xtd/forms/application>
#include <xtd/drawing/brushes>

using namespace xtd;
using namespace xtd::drawing;
using namespace xtd::windows::forms;

auto background_image(const drawing::size& size)->image {
  auto background_image = bitmap {size};
  auto g = graphics::from_image(background_image);
  g.fill_ellipse(brushes::dodger_blue(), 0, 0, background_image.width(), background_image.height());
  return background_image;
}

auto main()->int {
  auto form1 = form {};
  form1.background_image(background_image({1000, 1000}));
  form1.background_image_layout(xtd::forms::image_layout::stretch);
  application::run(form1);
}
```

# Using style_sheet

Specify your own style with the [style_sheet](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#a2ca00e4af32528998ef4dfc1222c172e) method. This is used when you don't want to use the full theme management.

```c++
#include <xtd/forms/application>

using namespace xtd;
using namespace xtd::windows::forms;

auto main()->int {
  auto form1 = form {};
  form1.style_sheet(
    "form {"
    "  border-radius: 50%;"
    "  margin: 0px 0px 0px 0px;"
    "  background-color: dodgerblue;"
    "}"
  );
  application::run(form1);
}
```

## Remarks

The style sheet is currently under development. Only a few controls work with this style sheet: button, control, form, label, link_label, panel, status_bar, status_panel, tab_page, toggle_button, tool_bar, tool_bar_button, user_control.

Choose your preferred method.

# Remarks

If you simply wish to change the control's background color (usually achieved by WM_ERASEBKGND), you can use the [background_color](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#ac4a13882c6b72f02d794871667cee61d) method.

# See

* [xtd Wiki](wiki)
