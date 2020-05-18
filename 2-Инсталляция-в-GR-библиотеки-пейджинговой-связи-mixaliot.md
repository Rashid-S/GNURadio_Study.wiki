## 2.1 



` cd Downloads/`

`unzip gr-mixalot-master.zip`

`cd gr-mixalot-master/`

`mkdir build && cd build`

`cmake ../`

`make -j3`

`sudo make install`

`cd ~`

`sudo vim .profile`

добавляем строку `export PYTHONPATH=/usr/local/lib/python2.7/dist-packages/mixalot`

`sudo ldconfig`
