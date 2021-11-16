# Welcome to the c_log wiki!

## Including to project
Once added to your project the file can be included as follows. Make sure the c_log.h file is in the include path of your project.
```
#include <c_log.h>
```
The logging can be disabled for release builds by defining a macro before including.
```
#define CL_LOG_DISABLED
#include <c_log.h>
```

## Example

The following example will create 2 loggers and show some output to demonstrate the capabilities of the library.

```
#include <stdlib.h>
#include <stdint.h>
#include <stdio.h>

//#define CL_LOG_DISABLED
#include <c_log.h>

int main(int argc, char **argv)
{
	CL_Logger *logger = CL_LOGGER_CREATE(1, "LOGGER", "[%T] (%N) %% %C%V\t%F, %L %M%C");
	CL_LOGGER_OUTPUT_ADD(logger, stdout, CL_COLOR_ENABLED);

	CL_Logger *logger2 = CL_LOGGER_CREATE(1, "LOGGER2", NULL);
	CL_LOGGER_OUTPUT_ADD(logger2, stdout, CL_COLOR_DISABLED);

	CL_LOG_TRACE(logger, "Hello World! %d", rand());
	CL_LOG_INFO(logger, "Hello World! %d", rand());
	CL_LOG_WARN(logger, "Hello World! %d", rand());
	CL_LOG_ERROR(logger, "Hello World! %d", rand());
	CL_LOG_FATAL(logger, "Hello World! %d", rand());

	CL_LOG_TRACE(logger2, "Hello World! %d", rand());
	CL_LOG_INFO(logger2, "Hello World! %d", rand());
	CL_LOG_WARN(logger2, "Hello World! %d", rand());
	CL_LOG_ERROR(logger2, "Hello World! %d", rand());
	CL_LOG_FATAL(logger2, "Hello World! %d", rand());

	CL_LOGGER_DESTROY(logger);
	CL_LOGGER_DESTROY(logger2);
}

```

## Functions

Note that these are macros that wrap functions. It is done this way so that the macros can pass the \_\_FILE\_\_ and \_\_LINE\_\_ defines directly to the functions instead of the programmer having to type those out as parameters of the function.

### CL_LOGGER_CREATE
```
CL_Logger *CL_LOGGER_CREATE(uint16_t output_count, const char *name, const char *pattern);
```
- `output count` how many output FILE structures are to be added with `CL_LOGGER_OUTPUT_ADD` to the logger. The value should be higher than zero.
- `name` the name of the logger which can be output when logging if it is contained in the pattern. If left NULL the logger will be named "UNNAMED".
- `pattern` a string that will define the format of the output when logging. It can contain any of the following formats:
  - `%F` the source file at which the logging was done (ex: main.c)
  - `%L` the line of the file at which the logging was done
  - `%T` the time at which the logging was done with HH:MM:SS format where HH is the hour, MM are the minutes and SS are the seconds
  - `%M` the message that is passed to the logging function
  - `%N` the name of the logger
  - `%C` the start and end of color. ex: %C Hello world %C ; in this case Hello world will be printed in color.
  - `%V` the name of the log level which can be TRACE, INFO, WARN, ERROR or FATAL

  If NULL is passed the pattern will be set to CL_DEFAULT_PATTERN macro which is defined in `c_log.h`.
  
  To put a `%` character in the pattern two percent signs must be put like so `%%`.

The function returns the pointer to the logger.

### CL_LOGGER_DESTROY
```
void CL_LOGGER_DESTROY(Logger *logger);
```
This function will free the data related to the logger.

### CL_LOGGER_OUTPUT_ADD
```
void CL_LOGGER_OUTPUT_ADD(CL_Logger *logger, FILE *file);
```
This function will add an output to a logger.

- `logger` the logger to which the output file will be added.
- `file` the file to be added as output. This can be `stdout`, `stderr` or any file from the file system.

If the file is `stdout` colors will be enabled.

### CL_LOG_...
```
void CL_LOG_TRACE(Logger *logger, const char *format, ...)
void CL_LOG_INFO(Logger *logger, const char *format, ...)
void CL_LOG_WARN(Logger *logger, const char *format, ...)
void CL_LOG_ERROR(Logger *logger, const char *format, ...)
void CL_LOG_FATAL(Logger *logger, const char *format, ...)
```
These functions are used to log using a specific logger.

- `logger` the logger used to output
- `format` and `...` these can be used like the in `printf` function

### Log Levels
```
typedef enum CL_LogLevel
{
	CL_LOG_LEVEL_FATAL = 0,
	CL_LOG_LEVEL_ERROR,
	CL_LOG_LEVEL_WARN,
	CL_LOG_LEVEL_INFO,
	CL_LOG_LEVEL_TRACE
} CL_LogLevel;
```
The different levels a logger can be at. No output will occur if the level of the logger is higher than the level of the function being called.
For example, if `CL_LOG_TRACE` is called when the level is set to `CL_LOG_LEVEL_WARN` no output will occur, however if `CL_LOG_ERROR` is called then output will occur.
By the default the logger is set to output everything and so is set to `CL_LOG_LEVEL_TRACE`.

### CL_LOG_LVL_SET
```
void CL_LOGGER_LVL_SET(CL_Logger *logger, CL_LogLevel lvl);
```
Sets the level at which the logger is to output.

### CL_LOG_LVL_GET
```
CL_LogLevel CL_LOGGER_LVL_GET(CL_Logger *logger);
```
Returns the set level of the specified logger.