# Install:
## 1. PocketSphinx:
`$sudo apt-get install git`

`$sudo apt-get install automake`

`$sudo apt-get install libtool`

`$sudo apt-get install bison`

`$sudo apt-get install python-dev`

`$sudo apt-get install swig`

`$sudo apt-get install make`

`$sudo apt-get install pkg-config`

`$git clone https://github.com/cmusphinx/sphinxbase.git`

`$cd sphinxbase`

`$./autogen.sh`

`$make`

`$sudo make install`

`$cd ..`

`$git clone git://github.com/cmusphinx/pocketsphinx.git`

`$cd pocketsphinx`

`$./autogen.sh`

`$make`

`$sudo make install`

`$cd ..`


### WAV needs to be:
 * mono channel
 * normalized
 * 16000 sample rate
 convert link: [convert to wav](http://audio.online-convert.com/convert-to-wav)

### Using PocketSphinx:
* Without timing:
`$pocketsphinx_continuous -infile sample.wav > decode-result.txt`
* With timing:
`pocketsphinx_continuous -time yes -infile sample.wav > decode-result.txt`

**Error1:**

When I run "without timing", There is an error called: 
`pocketsphinx_continuous: error while loading shared libraries:
libpocketsphinx.so.3: cannot open shared object file: No such file or directory`

Solution:
`$sudo nano /etc/ld.so.conf`

add `export LD_LIBRARY_PATH=/usr/local/lib/`

save and exit

`$sudo ldconfig`

**Error2:**

But when I install GStreamer, there is another problem `/sbin/ldconfig.real:/usr/local/lib/ is not a known library type`

Solution:
I deleted 'export LD_LIBRARY_PATH=/usr/local/lib/' in `/etc/ld.so.conf` and it works fine.

## 2. GStreamer and GTK+:
**Both:**
`$pip3 install PyGObject`

**GStreamer:**
`apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools`

**Add Enviroment variable in ~/.bashrc:**

`export GST_PLUGIN_PATH=$psprefix/lib/gstreamer-1.0`

## 3. Check that GStreamer is properly installed:

`pkg-config --modversion gstreamer-plugins-base-1.0`

**Error:**

`No package 'gstreamer-plugins-base-1.0' found`

Solution:
`$sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev`

