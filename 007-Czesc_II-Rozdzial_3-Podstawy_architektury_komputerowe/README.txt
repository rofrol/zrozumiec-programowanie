Mini-emulator maszyny wirtualnej opisanej w książce "Zrozumieć Programowanie".

Użycie:

```shell
$ nasm -f bin -o hello.bin hello.nasm
$ python3 vm.py hello.bin
Hello World
```

Wersja 1.1
- Wsparcie dla Python3

Wersja 1.00.2
- Poprawiony błąd w implementacji instrukcji vjmpr (skok był relatywny zamiast
  bezwzględnego). Podziękowania dla Jana K. za zgłoszenie błędu.

Wersja 1.00.1
- Poprawiony błąd w implementacji instrukcji vret i vpop (brakowało zwiększenia
  rejestru sp).

Wersja 1.0 - wersja "książkowa"

