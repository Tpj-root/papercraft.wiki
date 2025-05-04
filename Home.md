Welcome to the papercraft wiki!





```
git clone "https://github.com/osresearch/papercraft"
cd papercraft/
make


cat test2.stl | ./unfold > test2.svg
cat test3.stl | ./unfold > test3.svg
cat mobius-raw.stl | ./unfold > mobius-raw.svg
```




```
./hiddenwire --no-hidden --prune 1 -v < bunny.stl --camera 400,60,-600 --lookat 450,0,-800 --up 0,1,0 --fov 20 > testing.svg
https://github.com/osresearch/papercraft/issues/5

```

./hiddenwire --no-hiddenwire --prune 1 -v --camera 400,60,-600 --lookat 450,0,-800 --up 0,1,0 --fov 20 < test2.stl > testing.svg

**Retained 0 triangles, rejected 178 behind, 0 offscreen, 0 backface, 0 small**

Meaning:

All 178 triangles in test2.stl were rejected because they are behind the camera.


./hiddenwire --no-hiddenwire -v --camera 0,0,-1000 --lookat 0,0,0 --up 0,1,0 --fov 30 < test2.stl > test.svg



**Help**



```

https://drububu.com/miscellaneous/papercraft/index.html
https://hackaday.com/2018/12/27/when-unfolding-an-stl-in-software-math-isnt-the-tricky-part/
https://github.com/osresearch/papercraft
https://hackaday.com/tag/unfold-stl/
https://github.com/ad-si/awesome-fabrication
https://gitea.fablabchemnitz.de/vmario/inkscape-papercraft-unfold-stl/src/commit/ec5bbfe272454d0405462c6b9a40cf5ac45e1778
https://github.com/thecognifly/CogniFly-STL
https://github.com/osresearch/papercraft?tab=readme-ov-file
https://wiki.blender.jp/Extensions:2.6/Py/Scripts/Import-Export/Paper_Model
https://github.com/addam/Export-Paper-Model-from-Blender
https://blenderartists.org/t/export-paper-model/476597
https://archive.blender.org/wiki/2015/index.php/Extensions:2.6/Py/Scripts/Import-Export/Paper_Model/
https://addam.github.io/Export-Paper-Model-from-Blender/
https://archive.blender.org/wiki/2015/index.php/Extensions:2.6/Py/Scripts/Object/Convert_to_Armature/

```