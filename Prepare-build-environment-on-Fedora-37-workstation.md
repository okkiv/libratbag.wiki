````
toolbox create libratbag-build-f37
toolbox enter libratbag-build-f37
sudo dnf install gcc cmake meson systemd systemd-devel libevdev-devel glib2-devel json-glib-devel libunistring-devel check-devel valgrind swig python3-devel
````

build source
````
git clone https://github.com/okkiv/libratbag.git
cd libratbag
ninja -C builddir
````
