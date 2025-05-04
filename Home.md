Welcome to the papercraft wiki!




corners
hiddenwire
wireframe
unfold
stl-convert
faces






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




**Camera_view**
That camera is **in front**, looking toward the origin:

- **Position:** `0,0,-1000` → in front of the model (along -Z)
- **Lookat:** `0,0,0` → looking at the center
- **Up:** `0,1,0` → Y is up (normal front view)
- **So:** it's a **front view** (like standing in front of the model, looking toward it)

For a **top view**, use:

```bash
--camera 0,1000,0 --lookat 0,0,0 --up 0,0,-1
```


```

view X Y Plane (TOP)
./hiddenwire --no-hiddenwire -v --camera 10,10,-1000 --lookat 0,0,0 --up 0,1,0 --fov 30 < test3.stl > test_top.svg


Front
./hiddenwire --no-hiddenwire -v --camera 0,0,-1000 --lookat 0,0,0 --up 0,1,0 --fov 30 < test3.stl > test_front.svg



side view
./hiddenwire --no-hiddenwire -v --camera 1000,0,0 --lookat 0,0,0 --up 0,1,0 --fov 30 < test3.stl > test_side.svg
```





```
/hiddenwire --no-hiddenwire -v --camera 10,10,-1000 --lookat 0,0,0 --up 0,1,0 --fov 30 < Bunny-LowPoly.stl > test.svg
header: 'Bunny-LowPoly.stl'

```




<html><head></head><body><p>Here's a detailed table showing the camera and lookat settings for all 6 views (Front, Back, Top, Bottom, Left, and Right), with X, Y, Z values explained:</p>

View | Camera (X, Y, Z) | LookAt (X, Y, Z) | Up (X, Y, Z) | FOV | Description
-- | -- | -- | -- | -- | --
Front | 0, 0, -1000 | 0, 0, 0 | 0, 1, 0 | 30 | Camera is in front, looking toward the origin.
Back | 0, 0, 1000 | 0, 0, 0 | 0, 1, 0 | 30 | Camera is behind, looking at the origin (opposite of front).
Top | 0, 1000, 0 | 0, 0, 0 | 0, 0, -1 | 30 | Camera is above, looking downward at the origin.
Bottom | 0, -1000, 0 | 0, 0, 0 | 0, 0, 1 | 30 | Camera is below, looking upward at the origin.
Left | -1000, 0, 0 | 0, 0, 0 | 0, 1, 0 | 30 | Camera is on the left, looking at the origin.
Right | 1000, 0, 0 | 0, 0, 0 | 0, 1, 0 | 30 | Camera is on the right, looking at the origin.


<h3>How to Use These Views:</h3>
<ol>
<li>
<p><strong>Front view:</strong></p>
<pre><code class="language-bash">./hiddenwire --no-hiddenwire -v --camera 0,0,-1000 --lookat 0,0,0 --up 0,1,0 --fov 30 &lt; test3.stl &gt; test_front.svg
</code></pre>
</li>
<li>
<p><strong>Back view:</strong></p>
<pre><code class="language-bash">./hiddenwire --no-hiddenwire -v --camera 0,0,1000 --lookat 0,0,0 --up 0,1,0 --fov 30 &lt; test3.stl &gt; test_back.svg
</code></pre>
</li>
<li>
<p><strong>Top view:</strong></p>
<pre><code class="language-bash">./hiddenwire --no-hiddenwire -v --camera 0,1000,0 --lookat 0,0,0 --up 0,0,-1 --fov 30 &lt; test3.stl &gt; test_top.svg
</code></pre>
</li>
<li>
<p><strong>Bottom view:</strong></p>
<pre><code class="language-bash">./hiddenwire --no-hiddenwire -v --camera 0,-1000,0 --lookat 0,0,0 --up 0,0,1 --fov 30 &lt; test3.stl &gt; test_bottom.svg
</code></pre>
</li>
<li>
<p><strong>Left view:</strong></p>
<pre><code class="language-bash">./hiddenwire --no-hiddenwire -v --camera -1000,0,0 --lookat 0,0,0 --up 0,1,0 --fov 30 &lt; test3.stl &gt; test_left.svg
</code></pre>
</li>
<li>
<p><strong>Right view:</strong></p>
<pre><code class="language-bash">./hiddenwire --no-hiddenwire -v --camera 1000,0,0 --lookat 0,0,0 --up 0,1,0 --fov 30 &lt; test3.stl &gt; test_right.svg
</code></pre>
</li>
</ol>
<p>These settings will give you the six basic orthogonal views of your model.</p></body></html>







**Extra**



**corners**

```
cnc@debian:~/Desktop/BUILD_2/papercraft$ ./corners --help
./corners: unrecognized option '--help'
Usage: corners [options] -I stl-binary.stl > corners.scad
Options:
 -v | --verbose      Enable verbosity
 -i | --inset N      Inset mm
 -r | --radius N     Hole radius mm
 -I | --input file   Read binary STL from file
 -O | --output file  Write SVG to file
 -m | --model        Generate a 3D model instead of corners

cnc@debian:~/Desktop/BUILD_2/papercraft$ 




./corners -I test2.stl > test2_corner.scad

```











**Help**



```
https://trmm.net/Unfolding_STL/
https://trmm.net/Wireframe/
https://trmm.net/Category:3D_Printing/
https://www.nycresistor.com/2012/02/27/laser-slicing/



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



**Source**


```
https://www.nycresistor.com/2012/02/27/laser-slicing/
https://github.com/nophead/Skeinforge50plus/blob/master/skeinforge_application/skeinforge.py
https://github.com/makerbot/ReplicatorG
https://groups.google.com/g/makerbot



https://code.google.com/archive/p/replicatorg/downloads
https://github.com/makerbot/ReplicatorG
https://groups.google.com/g/makerbot
```

