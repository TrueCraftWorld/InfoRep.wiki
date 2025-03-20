## Сборка и установка по умолчанию
```bash
git clone https://github.com/TrueCraftWorld/StratifyQML

cd StratifyQML/StratifyLabs/UI  

qmake  

make -j8

sudo make install  
```

## Сборка и установка в состав другой версии Qt

```bash
git clone https://github.com/TrueCraftWorld/StratifyQML
cd StratifyQML/StratifyLabs/UI  

/path/to/other/qmake  

make -j8

sudo make install  
```
Если это была система, используемая для кросс-компиляции, то необходимо повторить [развертывание сборки Qt](https://github.com/TrueCraftWorld/InfoRep/wiki/%D0%9E-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B5-Qt#%D1%80%D0%B0%D0%B7%D0%B2%D0%BE%D1%80%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5), чтобы новые пакеты были добавлены на устройство.

## Запуск и просмотр документации
после установки библиотек можно запустить её документацию, которая расположена в 

`/path/to/Stratify/StratifyQML/StratifyLabs/Doc/`

в этой директории находится файл StratifyLabs-UI-Doc.qmlproject
необходимо открыть в его в QtCreator и запустить - появится интерфейс с документацией
Возможно понадобится установить qmlscene, и возможно, другие qml-модули 
```bash
sudo apt install qmlscene
```


## Использование
```qml
import StratifyLabs.UI 2.0  

SButton {}  
```