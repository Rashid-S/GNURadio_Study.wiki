## 1.1
В своих проектах я использую Raspberry Pi 3 B+ (далее - RPI) с ОС Raspbian Buster  
## 1.2.  
Обновить (установить) некоторые зависимости  
`sudo apt update --allow-releaseinfo-change`  
`sudo apt upgrade`  
`sudo apt install git cmake g++ libboost-all-dev libgmp-dev swig pkg-config python3-numpy python-numpy python3-mako python-mako python3-sphinx python-sphinx python3-lxml python-lxml doxygen libfftw3-dev libsdl1.2-dev libgsl-dev libqwt-qt5-dev libqt5opengl5-dev python3-pyqt5 liblog4cpp5-dev libcppunit-dev liborc-0.4-dev libzmq3-dev python3-yaml python-yaml python3-click python-click python3-click-plugins python-click-plugins python3-zmq python-zmq python3-scipy python-scipy libpthread-stubs0-dev libusb-1.0-0-dev libuhd-dev libcodec2-dev libthrift-dev python3-cheetah python-cheetah libcomedi-dev`
## 1.3.  
Рекомендуется сделать постоянным файл подкачки добавив строку в /etc/fstab  
`/swapfile  none  swap  sw  0  0`  
Инсталлировать GR  
`sudo apt-get install gnuradio gnuradio-dev`  
## 1.4. Инсталляция gr-osmosdr  
`cd ~`  
Обновить (установить) некоторые зависимости:  
`sudo apt-get install libitpp-dev gr-osmosdr libosmosdr-dev librtlsdr-dev libmirisdr-dev libhackrf-dev libairspy-dev libbladerf-dev libfreesrp-dev`  
Клонировать репозиторий:  
`git clone git://git.osmocom.org/gr-osmosdr`  
Далее последовательно:
`cd gr-osmosdr/`  
`mkdir build && cd build`  
``
## 1.5. Инсталляция модуля протокола пейджинговой связи POCSAG  
`cd ~`  
`cd Downloads/`  
Скачать по ссылке https://github.com/unsynchronized/gr-mixalot в zip-формате дистрибутив.  
Далее:  
`unzip gr-mixalot-master.zip`    
`cd gr-mixalot-master/`  
`mkdir build && cd build`  
`cmake ../`  
`make -j3`  
`make install`  
`sudo make install`  
`cd ~`  
`sudo vim .profile`  
и добавляем в файл .profile следующую строку  
`export PYTHONPATH=/usr/local/lib/python2.7/dist-packages/mixalot`  
Далее:  
`sudo ldconfig`  
`sudo reboot`  








