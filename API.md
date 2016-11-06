### EASY_END_BLOCK;
Ends last opened block.

### EASY_BLOCK(name, . . .);
Opens new profiler block. The block will be ended on it's destructor when closing brace will be met or it can be ended manually using `EASY_END_BLOCK` macro.

It's 1st parameter is name. It accepts C-strings and std::string. Compile-time strings are copied only after block close. Run-time strings are copied also on block begin.

Rest two optional parameters are (their order is not strict):

1. block color in 32-bit ARGB integer format (you can use one of predefined colors from `profiler::colors` namespace or create your own custom color);
2. block activity status (see `enum EasyBlockStatus`). All block statuses could be changed dynamically at run-time from EasyProfiler GUI. Default status is `profiler::ON`

Examples:
```cpp
#include <easy/profiler.h>

void foo(const char* loopName) {
    EASY_BLOCK("Red block", profiler::colors::Red); // A
    // some code
    EASY_END_BLOCK; // A end

    EASY_BLOCK(loopName, profiler::ON_WITHOUT_CHILDREN, profiler::colors::Amber700); // B
    for (int i = 0; i < 100; ++i) {
        EASY_BLOCK("Loop body"); // This block is disabled by parent activity status and will not be profiled
        // some code
    }
    EASY_BLOCK("Child", profiler::FORCE_ON); // C . This block will be profiled forcedly.
    // some another code
    EASY_END_BLOCK; // C end. This will never affect block B even if C status will be profiler::OFF.
    EASY_END_BLOCK; // This always refer to block B even if it's status will be profiler::OFF

    // some code
}
```