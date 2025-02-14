Link: https://docs.python.org/3/library/pydoc.html

## Instalacja
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez twórców Python'a

`pip install pydoc`

lub w razie problemów z wywołaniem narzędzia pip - wywołać moduł pip przez interpreter Python'a:

`python3 -m pip install pydoc`
## Użycie
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:

`pydoc -w MojaKlasa`

`pydoc -w MojModul/MojaKlasa`

Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:

`python3 -m pydoc -w MojaKlasa`

`python3 -m pydoc -w MojModul/MojaKlasa`
