# Tips&Tricks budowania OpenCv (Windows)
Wystarczy mieć CMake'a do budowy.
Dobrze mieć krótką ścieżke do sourców i miejsca gdzie sie buduje.  
Wiedza:  
[OpencvDoc](http://docs.opencv.org/3.0-beta/doc/tutorials/introduction/windows_install/windows_install.html#windowssetpathandenviromentvariable)

Jak po kliknięciu _Configure_ płacze że były błędy polecam z folderu _/modules_ wywalić foldery, których CMake pisze ze nie ma ścieżek do nich (np. _python_).

Najlepiej w _BUILD_ odznaczyć pole _BUILD_EXAMPLES_ (razem z tym generuje CMake około 200 projektów, bez tego tylko 49).

Jak macie również jakieś uwagi to zamieszczajcie śmiało :)
