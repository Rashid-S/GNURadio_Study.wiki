## 2.1 



``
## 2.2 Инсталляция в GR библиотеки пейджинговой связи mixaliot   
`cd ~`  
`sudo cd gr-mixalot-master`  
`wget https://github.com/unsynchronized/gr-mixalot.git`  
`cd Downloads/`  
`unzip gr-mixalot-master.zip`  
`cd gr-mixalot-master/`  
`mkdir build && cd build`  
`cmake ../`  
`make -j3`  
`sudo make install`  
`cd ~`  
`sudo vim .profile`  
и добавляем в файл `.profile` следующую строку  
`export PYTHONPATH=/usr/local/lib/python2.7/dist-packages/mixalot`  
Далее  
`sudo ldconfig`  
`sudo reboot`