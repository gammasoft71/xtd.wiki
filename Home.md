| [Home](https://github.com/gammasoft71/xtd/wiki) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Wiki](wiki) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) | [Website](https://gammasoft71.github.io/xtd/) |

[![xtd_background](https://github.com/gammasoft71/xtd/blob/master/docs/pictures/xtd_background.png)](https://gammasoft71.github.io/xtd)

(*) See [portability](https://gammasoft71.github.io/xtd/docs/documentation/portability#the-xtd-libraries-portability-list) for more information.

# Latest news

* [The new xtd website is online - February 9, 2023](https://gammasoft71.github.io/xtd/docs/news#the-new-xtd-website-is-online-february-9-2023)
* [xtd.tunit is compatible with Test Explorer window of Visual Studio 2019 or later - November 18, 2022](https://gammasoft71.github.io/xtd/docs/news#xtdtunit-is-compatible-with-test-explorer-window-of-visual-studio-2019-or-later-november-18-2022) 
* [Release xtd 0.1.0 (beta) - October 10, 2021](https://gammasoft71.github.io/xtd/docs/news#release-xtd-010-beta-october-10-2021) 

# Features

* Free and open-source ([MIT License](https://gammasoft71.github.io/xtd/docs/documentation/license)). A collection of native C++ classes libraries, to complete std.
* API close to the .net API with modern C++ approach and full integration with the std standard.
* xtd is designed to manage GUI controls and dialogs in pure [native mode](https://gammasoft71.github.io/xtd/docs/documentation/Guides/xtd.forms/Overview/control_appearance) or with [CSS styles](https://gammasoft71.github.io/xtd/docs/documentation/Guides/xtd.forms/Style%20sheets/style_sheets_overview).
* Written in efficient, modern c++17/20 with [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) programming idiom.
* And [highly portable](https://gammasoft71.github.io/xtd/docs/documentation/portability) and available on [many different platforms](https://gammasoft71.github.io/xtd/docs/documentation/portability).
* a collection of native C++ classes libraries, to complete std;

# xtd libraries architecture

[![architecture_logo](https://github.com/gammasoft71/xtd/blob/master/docs/pictures/block_diagram_onion.png)](https://gammasoft71.github.io/xtd/docs/documentation/Guides/Overview/Libraries/hierarchy)

xtd is composed of several libraries

### xtd.core

[![core](https://github.com/gammasoft71/xtd/blob/master/docs/pictures/xtd.core.png)](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__core.html)
The [xtd.core](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__core.html) library is modern C++17/20 libraries of classes, interfaces, and value types that provide access to system functionality. It is the foundation on which c++ applications, components, and controls are built.

### xtd.drawing

[![drawing](https://github.com/gammasoft71/xtd/blob/master/docs/pictures/xtd.drawing.png)](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__drawing.html)
The [xtd.drawing](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__drawing.html) library contains types that support basic GDI+ graphics functionality. Child namespaces support advanced two-dimensional and vector graphics functionality, advanced imaging functionality, and print-related and typographical services. A child namespace also contains types that extend design-time user-interface logic and drawing.

### xtd.forms

[![forms](https://github.com/gammasoft71/xtd/blob/master/docs/pictures/xtd.forms.png)](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__forms.html)
The [xtd.forms](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__forms.html) library contains classes for creating Windows-based applications that take full advantage of the rich user interface features available in the Microsoft Windows, Apple macOS and linux base operating system.

### xtd.tunit

[![tunit](https://github.com/gammasoft71/xtd/blob/master/docs/pictures/xtd.tunit.png)](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__tunit.html)
The [xtd.tunit](https://gammasoft71.github.io/xtd/reference_guides/latest/group__xtd__tunit.html) library is a unit-testing framework for modern C++17/20, inspired by [Microsoft.VisualStudio.TestTools.Cpp](https://docs.microsoft.com/en-us/visualstudio/test/microsoft-visualstudio-testtools-cppunittestframework-api-reference).

See [xtd libraries hierarchy](https://gammasoft71.github.io/xtd/docs/documentation/Guides/Overview/Libraries/hierarchy).

# Objectives and Mission

* xtd is a powerful, yet easy to use platform to build your applications upon.
* xtd is modular and scalable from embedded applications.
* xtd provides consistent, comprehensive and comprehensible programming interfaces.
* xtd favors simplicity over complexity ("as simple as possible, but not simpler").
* xtd aims for consistency in [design](https://gammasoft71.github.io/xtd/docs/documentation), [coding style](https://gammasoft71.github.io/xtd/docs/documentation/Design%20Guidelines/coding_conventions_guidelines) and [documentation](https://gammasoft71.github.io/xtd/reference_guides/latest/index.html).
* xtd emphasizes source code quality, in terms of readability, comprehensiveness, consistency, style and testability.
* xtd aims to make C++ programming fun again Guiding Principles
* Strong focus on code quality, style, consistency and code readability – all code must satisfy our [coding style guide](https://gammasoft71.github.io/xtd/docs/documentation/Design%20Guidelines).
* Strong focus on tests (automated [unit tests](https://github.com/gammasoft71/xtd/tree/master/tests) with high coverage).
* Build on top of solid foundations – use existing proven C, C++ or Objective-C libraries (e.g. Win32 APi, Gtk4, AppKit,...) where it makes sense.

# Getting Started

* [Installation](https://gammasoft71.github.io/xtd/docs/downloads) provides download and install documentation.
* [Guides](https://gammasoft71.github.io/xtd/docs/documentation/Guides) provides xtd guides and tutorials.
* [Examples](https://github.com/gammasoft71/xtd/blob/master/examples/README.md) provides some examples.
