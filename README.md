do you hate the idea of using [kernel32.FormatMessage](https://learn.microsoft.com/zh-cn/windows/win32/api/winbase/nf-winbase-formatmessage) to read Windows error messages? me too.

just add this header file in your code and call this method ```const system_error* get_win32_system_error(int dwCode)``` to easily do it.
