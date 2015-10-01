# Компиляция libjpeg под Linux.
1. Cкачать архив отсюда: http://www.ijg.org/files/jpegsrc.v9a.tar.gz 
2. Распаковать архив и выполнить в нём: <br>
  `$./configure --prefix=/usr/local`
  `$make`
  `$sudo make install`
3. Из директории home:
  `$export JPEG_DIR=/usr/local`
  `$ranlib /usr/local/lib/libjpeg.a`
  `$sudo ldconfig /usr/local/lib`

