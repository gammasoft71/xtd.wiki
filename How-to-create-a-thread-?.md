| [xtd](https://gammasoft71.github.io/xtd/) | [News](https://gammasoft71.github.io/xtd/docs/news) | [Gallery](https://gammasoft71.github.io/xtd/docs/gallery) | [Examples](https://gammasoft71.github.io/xtd/docs/examples) | [Downloads](https://gammasoft71.github.io/xtd/docs/downloads) | [Documentation](https://gammasoft71.github.io/xtd/docs/documentation) | [Wiki](Home) | [Support](https://gammasoft71.github.io/xtd/docs/Support) | [Sources](https://github.com/gammasoft71/xtd) | [Project](https://sourceforge.net/projects/xtdpro/) | [Gammasoft](https://github.com/gammasoft71/xtd/blob/master/docs/gammasoft.md) |

There are many method to create a simple thread with xtd.

# Using thread class instantiation

The usual first method is to create an instance of the [xtd::threading::thread](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html) class and associate a [delegate](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1delegate_3_01result__t_07arguments__t_8_8_8_08_4.html) with it to run in the thread.
You can [start](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a573cca51d21d56dcf79eaace281b74b0), [join](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a65fc3f1079b67eb775925c7f1cb69a56), [detach](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a5251f21f947f99a446a8bf6fbdd4cf95), control the [priority](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread.html#a93f0434156fb0f1d24763a645b9af70c), get and set properties and manage the created thread.

```c++
#include <xtd/threading/thread>
#include <xtd/console>

using namespace xtd;
using namespace xtd::threading;

auto main()->int {
  auto value = 0;
  console::write_line("Start : value = {}", value);
  
  auto some_thread = thread {[&] {
    // Do some work in the thread...
    console::write_line("(thread {}) Incrementing value...", thread::current_thread().managed_thread_id());
    for (auto index = 0; index < 300; ++index) {
      ++value;
      thread::sleep(1_ms);
    }
  }};
  
  // Running some_thread.
  some_thread.start();
  
  // Do some work in the main thread...
  console::write_line("(main thread {}) do something...", thread::current_thread().managed_thread_id());
  thread::sleep(100_ms);

  // Wait for the thread to finish.
  some_thread.join();

  console::write_line("Stop : value = {}", value);
}
```

# Using the begin_invoke and end_invoke methods of the delegate class

The [delegate](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1delegate_3_01result__t_07arguments__t_8_8_8_08_4.html) class contains [begin_invoke](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1delegate_3_01result__t_07arguments__t_8_8_8_08_4.html#a34a138490117bd2e0be35f2dd6d2dd68) and [end_invoke](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1delegate_3_01result__t_07arguments__t_8_8_8_08_4.html#a3a3567395acb85e56450ad762573babd) methods that allow you to easily execute a delegate in asynchronous mode.
These methods use the [thread_pool](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread__pool.html) class to distribute asynchronous tasks over a pool of threads managed for you.

```c++
#include <xtd/console>

using namespace xtd;

auto main()->int {
  auto value = 0;
  console::write_line("Start : value = {}", value);
  
  auto some_delegate = delegate<void()> {[&] {
    // Do some work in the thread...
    console::write_line("(thread {}) Incrementing value...", xtd::threading::thread::current_thread().managed_thread_id());
    for (auto index = 0; index < 300; ++index) {
      ++value;
      xtd::threading::thread::sleep(1_ms);
    }
  }};
  
  // Running some_thread.
  auto async_result = some_delegate.begin_invoke();
  
  // Do some work in the main thread...
  console::write_line("(main thread {}) do something...", xtd::threading::thread::current_thread().managed_thread_id());
  xtd::threading::thread::sleep(100_ms);

  // Wait for the delegate to finish.
  some_delegate.end_invoke(async_result);

  console::write_line("Stop : value = {}", value);
}
```

# Using the queue_user_work_item methods of the thread_pool class

The [queue_user_work_item](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread__pool.html#a6e1d511cd1dbe0a07b98128042118f3c) method of the [thread_pool](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread__pool.html) class is used to distribute asynchronous tasks to a thread pool managed on your behalf.

```c++
#include <xtd/threading/thread_pool>
#include <xtd/threading/manual_reset_event>
#include <xtd/console>

using namespace xtd;
using namespace xtd::threading;

auto main()->int {
  auto value = 0;
  console::write_line("Start : value = {}", value);
  auto event = manual_reset_event {};
  
  thread_pool::queue_user_work_item([&] {
    // Do some work in the thread...
    console::write_line("(thread {}) Incrementing value...", thread::current_thread().managed_thread_id());
    for (auto index = 0; index < 300; ++index) {
      ++value;
      thread::sleep(1_ms);
    }
    
    // Signal the end of task.
    event.set();
  });
  
  // Do some work in the main thread...
  console::write_line("(main thread {}) do something...", thread::current_thread().managed_thread_id());
  thread::sleep(100_ms);

  // Wait for thread_pool task to finish.
  event.wait_one();

  console::write_line("Stop : value = {}", value);
}
```

# Using the register_wait_for_single_object methods of the thread_pool class

The [register_wait_for_single_object](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread__pool.html#a21cce31828de40647b89320b2ace3a5e) method of the [thread_pool](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1threading_1_1thread__pool.html) class is used to distribute asynchronous tasks to a thread pool managed on your behalf.

```c++
#include <xtd/threading/thread_pool>
#include <xtd/threading/manual_reset_event>
#include <xtd/console>

using namespace xtd;
using namespace xtd::threading;

auto main()->int {
  auto value = 0;
  console::write_line("Start : value = {}", value);
  auto end_work_event = manual_reset_event {};
  
  thread_pool::register_wait_for_single_object(end_work_event, [&] {
    if (value == 0) console::write_line("(thread {}) Incrementing value...", thread::current_thread().managed_thread_id());
    if (value < 300) ++ value; // Do some work in the thread...
    else end_work_event.set(); // Signal the end of task.
  }, std::any {}, 1, false);
  
  // Do some work in the main thread...
  console::write_line("(main thread {}) do something...", thread::current_thread().managed_thread_id());
  thread::sleep(100_ms);
  
  // Wait for thread_pool task to finish.
  end_work_event.wait_one();
  
  console::write_line("Stop : value = {}", value);
}
```

# Using background_worker component

When you're in a GUI application, it's easiest to use the [background_worker](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1background__worker.html) component to create a thread. 
Indeed, the [background_worker](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1background__worker.html) component is designed so that [progress_changed](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1background__worker.html#a01b056bb600ffc6552edff4830361bf4) and [run_worker_completed](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1background__worker.html#a08a598bc14af024ea2a9d16b18925f22) events are called automatically in the main thread.
This means that the GUI can be updated directly in the events, without having to use the [invoke](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#ae0be25be7221a9405574f064e068d9ef) or [begin_invoke](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#ac29c89bd95b2ff955bcb6af6f9d1b77c) and [end_invoke](https://gammasoft71.github.io/xtd/reference_guides/latest/classxtd_1_1forms_1_1control.html#ab89377f2bb00740f397314bfee516e5b) methods.

```c++
#include <xtd/forms/application>
#include <xtd/forms/background_worker>
#include <xtd/forms/debug_form>

using namespace xtd;
using namespace xtd::diagnostics;
using namespace xtd::forms;

auto main()->int {
  auto debug_form1 = debug_form {};

  auto value = 0;
  debug::write_line("start : value = {}", value);
  
  auto backgound_worker1 = background_worker {};
  backgound_worker1.worker_supports_cancellation(true);
  backgound_worker1.do_work += [&] {
    for (auto index = 0; index < 300; ++index) {
      ++value;
      backgound_worker1.report_progress(value / 3);
      threading::thread::sleep(1_ms);
    }
  };
  backgound_worker1.run_worker_async();

  auto form1 = form {};
  form1.form_closed += [&] {
    backgound_worker1.cancel_async();
  };

  backgound_worker1.run_worker_completed += [&] {
    debug::write_line("stop : value = {}", value);
  };
  
  application::run(form1);
}
```

# Remarks

You can of course use [std::thread](https://en.cppreference.com/w/cpp/thread/thread) or any other third-party thread library.

# See

* [xtd.core](xtd.core-wiki)
* [Wiki](Home)
