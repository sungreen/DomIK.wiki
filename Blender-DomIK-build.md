**Как пропатчить Blender/DomIK?**
Нужно наложить патч на исходники blender стандартным образом, тобишь командой patch -p1<domik_file

**Как получить исходники Blender?**
* * mkdir ~/blender-git
* * cd ~/blender-git
* * git clone https://git.blender.org/blender.git
* * cd blender
* * git submodule update --init --recursive
* * git submodule foreach git checkout master
* * git submodule foreach git pull --rebase origin master

**Так как же всё таки пропатчить Blender/DomIK?**
* скачать последний файл с патчем, например этот https://github.com/sungreen/DomIK/blob/master/diff.v4-20170107_1157
* сохранить его в папке ~/blender-git/blender
* перейти в каталог cd  ~/blender-git/blender
* пропатчить patch -p1<diff.v4-20170107_1157

**и что дальше?**
собрать пропатчиный blender
* * mkdir ~/blender-git/build
* * cd ~/blender-git/build
* * cmake ../blender
* * make
* * make install
* * bin/blender