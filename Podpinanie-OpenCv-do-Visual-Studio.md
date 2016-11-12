# Podpinanie OpenCv do Visual Studio
1. Ustaw zmienne środowiskowe: _OPENCV_DIR_ na folder który został stworzony po zbudowaniu projektu _INSTALL_ (w moim przypadku to było: _OpenCv-build\install_), _PATH_ na folder _bin_ (_%OPENCV_DIR%\x64\vc12\bin_)
2. W Visualu wejdź w _Properties_ projektu i w _CUDA C\C++_ -> _General ustaw _Additional Include Directories_ na _%OPENCV_DIR%\include_
3. Wejdź w _Linker_ -> _General_ -> _Additional Library Directories_ folder _%OPENCV_DIR%\x64\vc12\lib
4. Mimo że pliki lib zostały ustawione to i tak trzeba powiedzieć linkerowi jakie są tam pliki
4.1. Tych plików troche będzie więc polecam tę komendę w CMD by zapisać wszystkie pliki z folderu do pliku: `dir /b "path" > myFiles.txt`, gdzie _'path'_: ścieżka do folderu
4.2. Weź wszytskie pliki _*.lib_ i dodaj je do _Linker_ -> _Input_ -> _Additional Dependencies_

Znane mi problemy:
Jeżeli przy kompilacji pojawia się błąd, ze biblioteka jest zbudowana dla systemu x64, to należy:
1. Wejdź w _Properties_ projektu
2. U góry po prawej będzie przycisk: _Configuration Manager_, kliknij go
3. W tabeli w kolumnie _Platform_ ustaw _x64_ (bądź dodaj nową)
To powinno rozwiązać problem.

_P.S. Wsyztskie kroki są dla Visual Studio 2013_