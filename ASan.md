# Address Sanitizer 
Тулза от гугла, чтобы находить ошибки в памяти в программах на C/C++. Встроен в LLVM с 3.1 в GCC с 4.8.
[link](https://github.com/google/sanitizers/wiki/addresssanitizer)

Чтобы использовать AddressSanitizer нужно скомпилировать и слинковатб программы с использованием clang с помощью ключа `-fsanitize=address`. `-fno-omit-frame-pointer` - для получения адекватных сообщений об ошибке.
`clang -fsanitize=address -O1 -fno-omit-frame-pointer -g   test_programm.c`
