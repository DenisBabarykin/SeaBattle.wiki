# Компиляция libjpeg под Linux.
1. Cкачать архив отсюда: http://www.ijg.org/files/jpegsrc.v9a.tar.gz 
2. Распаковать архив и выполнить в нём: <br>
  `$./configure --prefix=/usr/local` <br>
  `$make` <br>
  `$sudo make install` <br>
3. Из директории home: <br>
  `$export JPEG_DIR=/usr/local` <br>
  `$ranlib /usr/local/lib/libjpeg.a` <br>
  `$sudo ldconfig /usr/local/lib` <br>

