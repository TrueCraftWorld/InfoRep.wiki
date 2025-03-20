## Обычная сборка

### Скачивание исходников
в силу гегографии путь в удобный онлайн инсталлер нам заказан, поэтому...
```bash
mkdir QtFolder
cd QtFolder
wget https://mirrors.ustc.edu.cn/qtproject/archive/qt/5.15/5.15.16/single/qt-everywhere-opensource-src-5.15.16.tar.xz
tar -xf qt-everywhere-opensource-src-5.15.16.tar.xz
```

### Установка зависимостей
Перед сборкой Qt нужно установить все зависимости. без них,сборка может пройти успешно, но без какого-либо модуля.
Известный мне набор зависимостей для десктопа 
```bash
sudo apt-get install bison build-essential flex gperf ibgstreamer-plugins-base0.10-dev libasound2-dev libatkmm-1.6-dev libbz2-dev libcap-dev libcups2-dev libdrm-dev libegl1-mesa-dev libfontconfig1-dev libfreetype6-dev libgcrypt11-dev libglu1-mesa-dev libgstreamer0.10-dev libicu-dev libnss3-dev libpci-dev libpulse-dev libssl-dev libudev-dev libx11-dev libx11-xcb-dev libxcb-composite0 libxcb-composite0-dev libxcb-cursor-dev libxcb-cursor0 libxcb-damage0 libxcb-damage0-dev libxcb-dpms0 libxcb-dpms0-dev libxcb-dri2-0 libxcb-dri2-0-dev libxcb-dri3-0 libxcb-dri3-dev libxcb-ewmh-dev libxcb-ewmh2 libxcb-glx0 libxcb-glx0-dev libxcb-icccm4 libxcb-icccm4-dev libxcb-image0 libxcb-image0-dev libxcb-keysyms1 libxcb-keysyms1-dev libxcb-present-dev libxcb-present0 libxcb-randr0 libxcb-randr0-dev libxcb-record0 libxcb-record0-dev libxcb-render-util0 libxcb-render-util0-dev libxcb-render0 libxcb-render0-dev libxcb-res0 libxcb-res0-dev libxcb-screensaver0 libxcb-screensaver0-dev libxcb-shape0 libxcb-shape0-dev libxcb-shm0 libxcb-shm0-dev libxcb-sync-dev libxcb-sync0-dev libxcb-sync1 libxcb-util-dev libxcb-util0-dev libxcb-util1 libxcb-xevie0 libxcb-xevie0-dev libxcb-xf86dri0 libxcb-xf86dri0-dev libxcb-xfixes0 libxcb-xfixes0-dev libxcb-xinerama0 libxcb-xinerama0-dev libxcb-xkb-dev libxcb-xkb1 libxcb-xprint0 libxcb-xprint0-dev libxcb-xtest0 libxcb-xtest0-dev libxcb-xv0 libxcb-xv0-dev libxcb-xvmc0 libxcb-xvmc0-dev libxcb1 libxcb1-dev libxcomposite-dev libxcursor-dev libxdamage-dev libxext-dev libxfixes-dev libxi-dev libxrandr-dev libxrender-dev libxslt-dev libxss-dev libxtst-dev perl python ruby
```

### Конфигурация
Дальше нужно указать конфигурационные опции, для дескотопа всё достаточно просто (если версий надо несколько - лучше использовать install префикс), можно пропустить пакеты если нужно

```bash
mkdir build
cd build
../qt-everywhere-src-5.15.16/configure -opensource -confirm-license recheck-all -v -nomake tests -nomake examples
```
когда конфиг успешно завершится
```bash
make -j$(nproc)
sudo make install
```

## Сборка под другую архитектуру
Дисклеймер: успешно исполнено на FireFly Station M2, Station P1, StationP2, Orange Pi 4B с ArmbianTV. во всех остальных случаев более чем возможна дополнительная боль, особенно если нужны видеодрайвера
Дисклеймер 2: конфигурация здесь более конкретная и затачено под специфические задачи и легко может быть другой

### Подготовка сборочной директории
```bash
mkdir Qt5.15.16_armV8
cd Qt5.15.16_armV8
wget https://mirrors.ustc.edu.cn/qtproject/archive/qt/5.15/5.15.16/single/qt-everywhere-opensource-src-5.15.16.tar.xz
tar -xf qt-everywhere-opensource-src-5.15.16.tar.xz
mkdir build
mkdir sysroot
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
```

### Получение sysroot
Для удобства разворачиваем ssh-ключи на устройство и выкачиваем с него сисрут, который станет основой для конфигурирование Qt
Также в скачанных папках необходимо поправить символьные ссылки на относительные
```bash
export USER=someUser
export TARGET=192.168.1.65
ssh-keygen
ssh-copy-id $USER@$TARGET
rsync -avz $USER@$TARGET:/lib sysroot 
rsync -avz $USER@$TARGET:/usr/lib sysroot/usr 
rsync -avz $USER@$TARGET:/usr/include sysroot/usr
./sysroot-relativelinks.py sysroot
```

### Конфигурация
Добрались до конфигурирования
```bash
export PREFIX=/usr/local/qt5_aarch
export EXT_PREFIX=$PWD/qt5_aarch
export HOST_PREFIX=$PWD/host_qt5_aarch
export SYSROOT=$PWD/sysroot
export QT_FOLD=$PWD
export 
cd build
../qt-everywhere-src-5.15.16/configure -release \
-opengl es2 \
-xplatform linux-aarch64-gnu-g++ \
-device-option CROSS_COMPILE=/usr/bin/aarch64-linux-gnu- \
-sysroot $SYSROOT \
-gcc-sysroot \
-opensource \
-confirm-license \
-prefix $PREFIX \
-extprefix $EXT_PREFIX 
-hostprefix $HOST_PREFIX \
-pkg-config \
-eglfs \
-reduce-exports \
-kms \
-qpa eglfs \
-skip qtscript -skip qtwayland -skip qtwebengine -skip qtandroidextras -skip qtwinextras -skip qt3d -skip qtmacextras -skip qtpurchasing \
-no-pch -no-xcb -no-xcb-xlib -no-gtk -nomake tests -nomake examples -no-use-gold-linker -recheck-all -v 
```
когда конфиг успешно завершится
```bash
make -j$(nproc)
sudo make install
```

### Разворачивание
Переносим все либы на целевою систему и настраиваем использование установленного Qt в качестве основного
```bash
cd $QT_FOLD
rsync -avz qt5_aarch $USER@$TARGET:/usr/local
ssh $USER@$TARGET
echo /usr/local/qt5_aarch/lib | sudo tee /etc/ld.so.conf.d/qt5_aarch.conf
sudo ldconfig 
sudo su 
echo ‘QML2_IMPORT_PATH=”/usr/local/qt5_aarch/qml”’ >> /etc/environment
echo ‘QT_PLUGIN_PATH=”/usr/local/qt5_aarch/plugins”’ >> /etc/environment
exit 
exit
```


