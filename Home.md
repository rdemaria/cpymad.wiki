## Instruction to compile cpymad from sources for development in Linux

This is set of instruction to install and develop cpymad on Ubuntu

* Install prerequisites
```
sudo apt-get install libblas-dev liblapack-dev
```
* Clone repository for instance in `~/local`
```
cd ~/local/
git clone git@github.com:MethodicalAcceleratorDesign/MAD-X
git clone git@github.com:hibtc/cpymad.git
```
* Define target location for `libmadx.a`
```
export MADXDIR="$HOME/.local"
```

* Build `libmadx.a`
```
cd ~/local/MAD-X
mkdir build
cd ~/local/MAD-X/build
cmake \
    -DMADX_X11=OFF \
    -DMADX_STATIC=ON \
    -DMADX_ONLINE=OFF \
    -DBUILD_SHARED_LIBS=OFF \
    -DCMAKE_INSTALL_PREFIX=$MADXDIR \
    -DCMAKE_C_FLAGS="-fvisibility=hidden" \
    -DCMAKE_BUILD_TYPE=Release \
    -DMADX_INSTALL_DOC=OFF \
    ..
make -j install
```
* build cpymad extension
```
cd ~/local/cpymad
rm -r build/lib.linux*
python setup.py build_ext --no-X11 --blas --lapack --madxdir=$MADXDIR
```
* install python package
```
pip install -e .
```
The end results are the files:
* `$MADXDIR/lib/libmadx.a`
* `~/local/cpymad/src/cpymad/libmadx.cpython-37m-x86_64-linux-gnu.so`

