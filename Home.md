# Welcome to the c_log wiki!

## Including to project
Once added to your project the file can be included as follows.
```
#include <c_log.h>
```
The logging can be disabled for release builds by defining a macro before including.
```
#define CL_LOG_DISABLED
#include <c_log.h>
```

## Example

The following example is taken from the Sandbox folder of the project. It will create 2 loggers and show some output to demonstrate the capabilities of the library.

```
#include <stdlib.h>
#include <stdint.h>
#include <stdio.h>

//#define CL_LOG_DISABLED
#include <c_log.h>

int main(int argc, char **argv)
{
	CL_INIT();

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

	CL_TERMINATE();
}

```

## Functions

Note that these are macros that wrap functions. It is done this way so that the macros can pass the \_\_FILE\_\_ and \_\_LINE\_\_ defines directly to the functions instead of the programmer having to type those out as parameters of the function.

### CL_INIT
```
void CL_INIT(void);
```
This function will initialize the global data required to create and use loggers. If not called explicitly it will be called when creating a logger.

### CL_TERMINATE
```
void CL_TERMINATE(void);
```
This function will free the global data. This should only be called when all the loggers have been destroyed.

### CL_LOGGER_CREATE
```
CL_Logger *CL_LOGGER_CREATE(uint16_t output_count, const char *name, const char *pattern);
```
- output count -> how many output FILE structures are to be added with `CL_LOGGER_OUTPUT_ADD` to the logger. The value should be higher than zero.
- name -> the name of the logger which can be output when logging if it is contained in the pattern. If left NULL the logger will be named "UNNAMED".
- pattern -> a string that will define the format of the output when logging. It can contain any of the following formats:
  - %F -> the source file at which the logging was done (ex: main.c)
  - %L -> the line of the file at which the logging was done
  - %T -> the time at which the logging was done with HH:MM:SS format where HH is the hour, MM are the minutes and SS are the seconds
  - %M -> the message that is passed to the logging function
  - %N -> the name of the logger
  - %C -> the start and end of color. ex: %C Hello world %C ; in this case Hello world will be printed in color.
  - %V -> the name of the log level which can be TRACE, INFO, WARN, ERROR or FATAL

  If NULL is passed the pattern will be set to CL_DEFAULT_PATTERN macro which can be changed when compiling the `c_log.c` file by adding a 
  define to the build configuration.
  
  To put a `%` character in the pattern two percent signs must be put like so `%%`.

The function returns the pointer to the logger.

### CL_LOGGER_DESTROY
```
void CL_LOGGER_DESTROY(Logger *logger);
```
This function will free the data related to the logger.

### CL_LOGGER_OUTPUT_ADD
```
void CL_LOGGER_OUTPUT_ADD(CL_Logger *logger, FILE *file, uint8_t color_enabled);
```
This function will add an output to a logger.

- logger -> the logger to which the output file will be added.
- file -> the file to be added as output. This can be `stdout`, `stderr` or any file from the file system.
- color_enabled -> whether to enable colors in the output. This option can be either `CL_COLOR_ENABLED` or `CL_COLOR_DISABLED`. If the file is from the file system the colors should be disabled.

### CL_LOG_...
```
void CL_LOG_TRACE(Logger *logger, const char *format, ...)
void CL_LOG_INFO(Logger *logger, const char *format, ...)
void CL_LOG_WARN(Logger *logger, const char *format, ...)
void CL_LOG_ERROR(Logger *logger, const char *format, ...)
void CL_LOG_FATAL(Logger *logger, const char *format, ...)
```
These functions are used to log using a specific logger.

- logger -> the logger used to output
- format and ... -> these can be used like the printf function